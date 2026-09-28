# Test reports: run 32

Trigger: push

Ref: v2.7.2

Commit: [9b56c0f56ab75f9bba0fa7b64db1ebd0008fec69](https://github.com/contd/kube-cluster-ui/commit/9b56c0f56ab75f9bba0fa7b64db1ebd0008fec69)

- [GitHub Actions run](https://github.com/contd/kube-cluster-ui/actions/runs/36417495359)

# Automated Test Reports

## Unit Tests

**Total:** 68 (Passed: 68 | Failed: 0 | Flaky: 0 | Skipped: 0)

| Status | Test | Duration |
| --- | --- | ---: |
| Passed | renderer.unit.test.ts: renderer pure helpers parses kubectl command aliases: k get pods | 2 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers parses kubectl command aliases: kubectl get pods -n "blue team" | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers parses kubectl command aliases: k | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers parses kubectl command aliases: kubectl | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers rejects empty commands and context overrides: | 1 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers rejects empty commands and context overrides: | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers rejects empty commands and context overrides: get pods --context prod | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers rejects empty commands and context overrides: k get pods --kubeconfig custom-config | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers objectValue returns { nested: { value: 1 } } | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers objectValue returns { nested: { value: 'two' } } | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers stringValue formats hello | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers stringValue formats undefined | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers metadata and resourceName resolve names | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers metadata and resourceName resolve names | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers resource identity helpers resolve { kind: 'Pod', metadata: { name: 'api', namespace: 'platform', creationTimestamp: '2026-09-28T09:45:20.772Z', labels: { app: 'api', 'app.kubernetes.io/managed-by': 'kube-cluster-ui' } }, spec: { nodeName: 'node-a', restartPolicy: 'Always' }, status: { phase: 'Running', podIP: '10.244.6.121', containerStatuses: [ { name: 'container-1', ready: true, restartCount: +0 }, { name: 'container-2', ready: true, restartCount: +0 } ] } } | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers resource identity helpers resolve { kind: 'Pod', metadata: { name: 'worker', namespace: 'payments', creationTimestamp: '2026-09-26T11:45:20.772Z', labels: { app: 'worker', 'app.kubernetes.io/managed-by': 'kube-cluster-ui' } }, spec: { nodeName: 'node-b', restartPolicy: 'Always' }, status: { phase: 'Pending', podIP: '10.244.9.39', containerStatuses: [ { name: 'container-1', ready: false, restartCount: 3 } ] } } | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers age formats recent and old timestamps | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers age formats recent and old timestamps | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers podReady reports container readiness | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers podReady reports container readiness | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers workloadReady reports replicas | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers workloadReady reports replicas | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers nodePressure reports node readiness | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers nodePressure reports node readiness | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers statusFor returns resource status | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers statusFor returns resource status | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers statusTone classifies resource status | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers statusTone classifies resource status | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers columnsFor defines columns for nodes | 1 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers columnsFor defines columns for pods | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers counts node taints | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers formats node memory as human-readable capacity | 1 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers reads Job lifecycle columns from Kubernetes results | 1 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers reads CronJob columns from Kubernetes results | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers reads Persistent Volume columns from Kubernetes results | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers reads Namespace columns from Kubernetes results | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers maps Persistent Volume phases to display status | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers reads StorageClass columns from Kubernetes results | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers escapeHtml escapes unsafe markup | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers escapeHtml escapes unsafe markup | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers formatManifest emits sanitized YAML | 5 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers formatManifest emits sanitized YAML | 1 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers highlightYaml adds name: api classes | 1 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers highlightYaml adds enabled: true # active classes | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers contextLabel chooses a readable label | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers contextLabel chooses a readable label | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers kindLabel formats resource kinds | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers kindLabel formats resource kinds | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers timestamp returns ISO values | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers timestamp returns ISO values | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers creates two demo snapshots with complete resource collections | 2 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers namespace creates valid resources | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers namespace creates valid resources | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers node creates named resources | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers node creates named resources | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers service creates named resources | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers service creates named resources | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers ingress creates named resources | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers ingress creates named resources | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers configMap creates named resources | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers configMap creates named resources | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers secret creates named resources | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers secret creates named resources | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers pvc creates named resources | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers pvc creates named resources | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers event creates typed resources | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers event creates typed resources | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers creates two daemonset fixtures | 0 ms |


## End-to-End Tests

**Total:** 40 (Passed: 39 | Failed: 0 | Flaky: 0 | Skipped: 1)

| Status | Test | Duration |
| --- | --- | ---: |
| Skipped | demo-video.spec.ts: demo video flow › switches between Pods and Nodes and opens a Pod detail panel | 0 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Nodes view renders test resources | 590 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Namespaces view renders test resources | 590 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Pods view renders test resources | 458 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Deployments view renders test resources | 482 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › DaemonSets view renders test resources | 432 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › StatefulSets view renders test resources | 459 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › ReplicaSets view renders test resources | 534 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Jobs view renders test resources | 563 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › CronJobs view renders test resources | 541 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › PV view renders test resources | 520 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Storage Class view renders test resources | 466 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Services view renders test resources | 387 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Ingresses view renders test resources | 447 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Service Accounts view renders test resources | 453 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Cluster Roles view renders test resources | 450 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Roles view renders test resources | 507 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Cluster Role Bindings view renders test resources | 437 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Role Bindings view renders test resources | 489 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › ConfigMaps view renders test resources | 472 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Secrets view renders test resources | 374 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › PVCs view renders test resources | 461 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Events view renders test resources | 497 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Dashboard view renders the summary grid | 409 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Settings view renders configuration and CLI paths | 452 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Settings view renders editable saved kubeconfigs | 416 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Settings opens from Help and the toolbar and persists the kubeconfig path | 712 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › hides zero nav counts until a resource collection loads | 363 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › shows CLI availability in hover tooltips | 531 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › disables and dims the terminal when kubectl is unavailable | 734 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › marks Docker and kind unavailable without disabling the terminal | 621 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › runs kubectl with the selected context and highlights its output | 992 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › navigation groups can be collapsed and expanded | 1.04 s |
| Passed | renderer.spec.ts: Kube Cluster UI views › shows container squares while retaining the standard Pod status dot | 310 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › navigates through every left navigation section with complete views | 1.91 s |
| Passed | renderer.spec.ts: Kube Cluster UI views › captures the default interface screenshot | 320 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › captures the dark mode interface screenshot | 337 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › opens and closes the resource inspector | 400 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › sorts a view by clicking a column heading | 419 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › switches theme and compact density modes | 323 ms |
