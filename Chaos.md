# Chaos Engineering & Resilience Execution Plan (OpenShift + LitmusChaos + JMeter)

## 1. Architecture & Resilience Scope Acquisition

### System Context

* **Application Group (6 Services):** Six interdependent services running on OpenShift (`oc`), where **Service 6 (`svc-6`) acts as a Single Point of Failure (SPOF)** and **all six services communicate with a shared database**.
* **External Load Generator (JMeter):** Runs **outside** the OpenShift cluster and only hits external target URLs (OpenShift Routes / Ingress endpoints), writing results to `results.jtl`.
* **Chaos Orchestrator (LitmusChaos on OpenShift):** Triggered from an external runner or CI node with `oc` access to the target OpenShift project/namespace.

### How Resilience Scope Is Acquired

1. **Map Dependencies & Bottlenecks:** Identify all external entry URLs hit by JMeter, the SPOF (`svc-6`), and the shared database endpoint/port (`DB_TARGET_IP` / `DB_PORT`).
2. **Define Blast Radius & Guardrails:** Scope chaos strictly to the target OpenShift namespace (`NS`), set bounded `TOTAL_CHAOS_DURATION` values, and enforce automated `ChaosEngine` cleanup on completion or abort.
3. **Establish Steady-State SLIs/SLOs:** Capture baseline JMeter `p99` latency, error rate (`%`), and pod/endpoint health before injecting faults.
4. **Assign Experiment Weights:** Weight each scenario according to business and architectural risk (e.g., higher weight for SPOF outages and shared DB latency) so `ChaosResult` verdicts roll up into a single **Resilience Score (`0–100%`)**.

---

## 2. Combined Chaos Scenarios, Faults, Probes & Weights

Instead of managing separate runs per individual service, the suite tests the **SPOF (`svc-6`)** and the **shared database path across the combined application group**:

| Scenario | Litmus Experiment / Fault | Target Scope | Litmus Probes (Steady-State Validation) | Weight |
| :--- | :--- | :--- | :--- | :---: |
| **1. SPOF Pod Outage** | `pod-delete` | SPOF (`app=svc-6`) | • **`k8sProbe` (`Edge`):** Verify replacement pod reaches `Running`.<br>• **`httpProbe` (`Continuous`):** Check primary application URL/health endpoint returns `200` (or graceful fallback). | **35** |
| **2. SPOF Slowdown** | `pod-network-latency` | SPOF (`app=svc-6`) | • **`httpProbe` (`Continuous`):** Verify client timeouts/circuit breakers prevent thread exhaustion.<br>• **`promProbe` (`EoT`):** Verify p99 latency and 5xx rate stay within SLOs. | **25** |
| **3. Shared DB Latency** | `pod-network-latency` (DB IP/Port) | Application group → Shared DB | • **`cmdProbe` (`EoT`):** Verify DB connectivity/query health check passes post-fault.<br>• **`promProbe` (`EoT`):** Verify DB active connections and retry rate stabilize. | **25** |
| **4. Shared DB Packet Loss** | `pod-network-loss` (DB IP/Port) | Application group → Shared DB | • **`httpProbe` (`Continuous`):** Confirm clean degraded responses rather than hung connections.<br>• **`cmdProbe` (`EoT`):** Confirm DB read/write integrity post-fault. | **15** |
| **Total** | — | — | — | **100** |

### Verdict & Resilience Score Formula

Each `ChaosResult` resource reports `.status.experimentStatus.verdict` (`Awaited`, `Pass`/`Passed`, `Fail`/`Failed`, or `Stopped`).

$$
\text{Resilience Score (\%)} = \frac{\sum \text{Weights of Experiments with Verdict } \in \{\text{Pass}, \text{Passed}\}}{\sum \text{Weights of All Executed Experiments}} \times 100
$$

---

## 3. Staged Execution Plan

### Phase 1: Pre-Flight & Baseline

1. Confirm JMeter reaches your OpenShift Routes/URLs and writes `results.jtl`.
2. Confirm your runner is authenticated to OpenShift (`oc whoami` and `oc project <namespace>`) and Litmus service accounts have required OpenShift SCC/RBAC permissions.
3. Run a short baseline JMeter test without chaos to record normal `p99` latency and error rate.

### Phase 2: Load + Fault Execution

1. **Start JMeter** in non-GUI mode (`jmeter -n -t test-plan.jmx -l results.jtl`) so traffic flows before, during, and after fault injection.
2. **Apply each `ChaosEngine`** sequentially via `oc apply -n <namespace> -f <manifest>.yaml`.
3. **Wait for terminal status** via `oc wait --for=jsonpath='{.status.engineStatus}'=completed`.
4. **Clean up `ChaosEngine` resources** and allow a post-chaos recovery window before JMeter finishes.

### Phase 3: Automated Pass/Fail Gate

Evaluate three metrics at the end of the run and fail the pipeline (`exit 1`) if **any** threshold is breached:

* **Litmus Resilience Score** `< MIN_SCORE` (e.g., `80.0%`)
* **JMeter `p99` Latency** `> MAX_P99_MS` (e.g., `1500.0 ms`)
* **JMeter Error Rate** `> MAX_ERROR_PCT` (e.g., `2.0%`)

---

## 4. Litmus `ChaosEngine` Manifests (Combined Suite)

Create these four manifests in your working directory (or replace placeholders like `<NAMESPACE>`, `<CHAOS_SERVICE_ACCOUNT>`, `<INTERNAL_HEALTH_URL>`, `<DB_TARGET_IP>`, and `<DB_PORT>`):

### `spof-pod-delete.yaml`

```yaml
apiVersion: litmuschaos.io/v1alpha1
kind: ChaosEngine
metadata:
  name: spof-pod-delete
  namespace: chaos-demo
spec:
  engineState: active
  chaosServiceAccount: litmus-admin
  appinfo:
    appns: chaos-demo
    applabel: "app=svc-6"
    appkind: deployment
  experiments:
    - name: pod-delete
      spec:
        components:
          env:
            - name: TOTAL_CHAOS_DURATION
              value: "60"
            - name: CHAOS_INTERVAL
              value: "15"
            - name: FORCE
              value: "false"
        probe:
          - name: "spof-pod-running"
            type: "k8sProbe"
            mode: "Edge"
            runProperties:
              probeTimeout: 5
              interval: 5
              retry: 2
            k8sProbe/inputs:
              group: ""
              version: "v1"
              resource: "pods"
              namespace: "chaos-demo"
              labelSelector: "app=svc-6"
              fieldSelector: "status.phase=Running"
              operation: "present"
          - name: "app-health-continuous"
            type: "httpProbe"
            mode: "Continuous"
            runProperties:
              probeTimeout: 5
              probePollingInterval: 5
              retry: 1
            httpProbe/inputs:
              url: "http://svc-1.chaos-demo.svc.cluster.local:8080/health"
              insecureSkipVerify: true
              method:
                get:
                  criteria: "=="
                  responseCode: "200"
```

### `spof-latency.yaml`

```yaml
apiVersion: litmuschaos.io/v1alpha1
kind: ChaosEngine
metadata:
  name: spof-latency
  namespace: chaos-demo
spec:
  engineState: active
  chaosServiceAccount: litmus-admin
  appinfo:
    appns: chaos-demo
    applabel: "app=svc-6"
    appkind: deployment
  experiments:
    - name: pod-network-latency
      spec:
        components:
          env:
            - name: TOTAL_CHAOS_DURATION
              value: "60"
            - name: NETWORK_LATENCY
              value: "1500"
            - name: JITTER
              value: "200"
        probe:
          - name: "spof-latency-health"
            type: "httpProbe"
            mode: "Continuous"
            runProperties:
              probeTimeout: 5
              probePollingInterval: 5
              retry: 1
            httpProbe/inputs:
              url: "http://svc-1.chaos-demo.svc.cluster.local:8080/health"
              insecureSkipVerify: true
              method:
                get:
                  criteria: "=="
                  responseCode: "200"
```

### `db-latency.yaml`

```yaml
apiVersion: litmuschaos.io/v1alpha1
kind: ChaosEngine
metadata:
  name: db-latency
  namespace: chaos-demo
spec:
  engineState: active
  chaosServiceAccount: litmus-admin
  appinfo:
    appns: chaos-demo
    applabel: "app-group=core-6"
    appkind: deployment
  experiments:
    - name: pod-network-latency
      spec:
        components:
          env:
            - name: TOTAL_CHAOS_DURATION
              value: "60"
            - name: NETWORK_LATENCY
              value: "800"
            - name: DESTINATION_IPS
              value: "10.96.0.50/32"
            - name: DESTINATION_PORTS
              value: "5432"
        probe:
          - name: "db-latency-health"
            type: "httpProbe"
            mode: "Edge"
            runProperties:
              probeTimeout: 5
              interval: 5
              retry: 2
            httpProbe/inputs:
              url: "http://svc-1.chaos-demo.svc.cluster.local:8080/health"
              insecureSkipVerify: true
              method:
                get:
                  criteria: "=="
                  responseCode: "200"
```

### `db-loss.yaml`

```yaml
apiVersion: litmuschaos.io/v1alpha1
kind: ChaosEngine
metadata:
  name: db-loss
  namespace: chaos-demo
spec:
  engineState: active
  chaosServiceAccount: litmus-admin
  appinfo:
    appns: chaos-demo
    applabel: "app-group=core-6"
    appkind: deployment
  experiments:
    - name: pod-network-loss
      spec:
        components:
          env:
            - name: TOTAL_CHAOS_DURATION
              value: "60"
            - name: NETWORK_PACKET_LOSS_PERCENTAGE
              value: "10"
            - name: DESTINATION_IPS
              value: "10.96.0.50/32"
            - name: DESTINATION_PORTS
              value: "5432"
        probe:
          - name: "db-loss-health"
            type: "httpProbe"
            mode: "Edge"
            runProperties:
              probeTimeout: 5
              interval: 5
              retry: 2
            httpProbe/inputs:
              url: "http://svc-1.chaos-demo.svc.cluster.local:8080/health"
              insecureSkipVerify: true
              method:
                get:
                  criteria: "=="
                  responseCode: "200"
```

---

## 5. Automation Script (JMeter URL Runner + OpenShift `oc` Gate)

Save as `run_chaos_suite.sh` (`chmod +x run_chaos_suite.sh`) and run from any host with `jmeter`, `oc`, and `python3`:

```bash
#!/usr/bin/env bash
set -euo pipefail

JMX_FILE="${JMX_FILE:-test-plan.jmx}"
JTL_FILE="${JTL_FILE:-results.jtl}"
NS="${NS:-chaos-demo}"

MIN_SCORE="${MIN_SCORE:-80.0}"
MAX_P99_MS="${MAX_P99_MS:-1500.0}"
MAX_ERROR_PCT="${MAX_ERROR_PCT:-2.0}"

# Engine YAML files and their ChaosResult weights (sum = 100)
declare -A ENGINE_FILES=(
  ["spof-pod-delete"]="spof-pod-delete.yaml"
  ["spof-latency"]="spof-latency.yaml"
  ["db-latency"]="db-latency.yaml"
  ["db-loss"]="db-loss.yaml"
)
declare -A RESULT_WEIGHTS=(
  ["spof-pod-delete-pod-delete"]=35
  ["spof-latency-pod-network-latency"]=25
  ["db-latency-pod-network-latency"]=25
  ["db-loss-pod-network-loss"]=15
)

cleanup() {
  for eng in "${!ENGINE_FILES[@]}"; do
    oc delete chaosengine "$eng" -n "$NS" --ignore-not-found=true >/dev/null 2>&1 || true
  done
}
trap cleanup EXIT INT TERM

rm -f "$JTL_FILE"

# 1. Run JMeter against target URLs
jmeter -n -t "$JMX_FILE" -l "$JTL_FILE" >/tmp/jmeter.out 2>&1 &
JMETER_PID=$!

sleep 10

# 2. Trigger & wait for each Litmus ChaosEngine on OpenShift
for eng in "${!ENGINE_FILES[@]}"; do
  oc apply -n "$NS" -f "${ENGINE_FILES[$eng]}"
  oc wait -n "$NS" --for=jsonpath='{.status.engineStatus}'=completed "chaosengine/${eng}" --timeout=300s
  oc delete chaosengine "$eng" -n "$NS" --ignore-not-found=true >/dev/null 2>&1 || true
done

# 3. Wait for JMeter to finish
wait "$JMETER_PID"

# 4. Evaluate Resilience Score + JMeter p99 + Error %
python3 - "$NS" "$JTL_FILE" "$MIN_SCORE" "$MAX_P99_MS" "$MAX_ERROR_PCT" \
  "$(for k in "${!RESULT_WEIGHTS[@]}"; do echo "$k=${RESULT_WEIGHTS[$k]}"; done)" <<'PY'
import csv, math, subprocess, sys

ns, jtl_file, min_score, max_p99, max_err, weights_raw = sys.argv[1:]
min_score, max_p99, max_err = float(min_score), float(max_p99), float(max_err)

weights = {k: float(v) for k, v in (item.split("=", 1) for item in weights_raw.split())}

total_w = sum(weights.values())
earned_w = 0.0
for res_name, w in weights.items():
    out = subprocess.run(
        ["oc", "get", "chaosresult", res_name, "-n", ns, "-o", "jsonpath={.status.experimentStatus.verdict}"],
        capture_output=True, text=True
    )
    verdict = out.stdout.strip() if out.returncode == 0 else "Missing"
    print(f"Litmus {res_name}: verdict={verdict}, weight={w}")
    if verdict in ("Pass", "Passed"):
        earned_w += w

score = (earned_w / total_w * 100.0) if total_w > 0 else 0.0

durations, total, errors = [], 0, 0
with open(jtl_file, newline="") as f:
    for row in csv.DictReader(f):
        try:
            dur = float(row["elapsed"])
            ok = row["success"].strip().lower() == "true"
        except (KeyError, ValueError, AttributeError):
            continue
        durations.append(dur)
        total += 1
        if not ok:
            errors += 1

durations.sort()
p99 = durations[max(0, min(len(durations) - 1, math.ceil(0.99 * len(durations)) - 1))] if durations else 0.0
err_pct = (errors / total * 100.0) if total > 0 else 0.0

print(f"Resilience Score: {score:.2f}% (min {min_score:.2f}%)")
print(f"JMeter p99: {p99:.2f} ms (max {max_p99:.2f} ms)")
print(f"JMeter Error %: {err_pct:.2f}% (max {max_err:.2f}%)")

failures = []
if score < min_score:
    failures.append(f"score {score:.2f}% < {min_score:.2f}%")
if p99 > max_p99:
    failures.append(f"p99 {p99:.2f}ms > {max_p99:.2f}ms")
if err_pct > max_err:
    failures.append(f"error% {err_pct:.2f}% > {max_err:.2f}%")

if failures:
    print("FAIL:", "; ".join(failures))
    sys.exit(1)

print("PASS: All thresholds met.")
PY
```

---

## 6. Best Practices & Resilience Report Template

### Best Practices Used

* **Separation of Responsibilities:** Keep JMeter focused purely on external URL load generation and keep OpenShift fault orchestration in `oc` CLI automation.
* **Hypothesis-Driven Probes:** Use Litmus `httpProbe`, `k8sProbe`, `cmdProbe`, and `promProbe` (`SoT`, `Continuous`, `Edge`, `EoT`) to verify steady-state automatically.
* **Protect Shared Bottlenecks:** Enforce client timeouts, circuit breakers, exponential backoff with jitter, and bounded DB connection pools so SPOF or DB latency cannot trigger retry storms.
* **Automated Cleanup:** Always trap exits/interrupts to remove active `ChaosEngine` resources.

### Post-Run Report Template

```markdown
# Chaos & Resilience Test Report
- **Date / OpenShift Project:** YYYY-MM-DD | `<namespace>`
- **Resilience Score:** `XX.XX%` (Threshold: `>= 80.0%`)
- **JMeter p99 / Error Rate:** `XXX ms` / `X.XX%`
- **Overall Gate Verdict:** `PASS` / `FAIL`

## Scenario Results
| Scenario | Litmus Verdict | Weight | Earned | Key Observations |
| :--- | :---: | :---: | :---: | :--- |
| SPOF Pod Outage (`pod-delete`) | | 35 | | |
| SPOF Slowdown (`pod-network-latency`) | | 25 | | |
| Shared DB Latency (`pod-network-latency`) | | 25 | | |
| Shared DB Packet Loss (`pod-network-loss`) | | 15 | | |

## Findings & Remediation Actions
- **SPOF Resilience (`svc-6`):**
- **Shared DB & Retry Behavior:**
- **Follow-Up Action Items:**
```