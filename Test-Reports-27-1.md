# Test reports: run 27

Trigger: push

Ref: v2.6.4

Commit: [61ab48c0a8996369dfaa3a0ff83aace1b71575b3](https://github.com/contd/kube-cluster-ui/commit/61ab48c0a8996369dfaa3a0ff83aace1b71575b3)

- [GitHub Actions run](https://github.com/contd/kube-cluster-ui/actions/runs/36210069370)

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
| Passed | renderer.unit.test.ts: renderer pure helpers resource identity helpers resolve { kind: 'Pod', metadata: { name: 'api', namespace: 'platform', creationTimestamp: '2026-09-25T23:56:44.015Z', labels: { app: 'api', 'app.kubernetes.io/managed-by': 'kube-cluster-ui' } }, spec: { nodeName: 'node-a', restartPolicy: 'Always' }, status: { phase: 'Running', podIP: '10.244.9.67', containerStatuses: [ { name: 'container-1', ready: true, restartCount: +0 }, { name: 'container-2', ready: true, restartCount: +0 } ] } } | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers resource identity helpers resolve { kind: 'Pod', metadata: { name: 'worker', namespace: 'payments', creationTimestamp: '2026-09-24T01:56:44.015Z', labels: { app: 'worker', 'app.kubernetes.io/managed-by': 'kube-cluster-ui' } }, spec: { nodeName: 'node-b', restartPolicy: 'Always' }, status: { phase: 'Pending', podIP: '10.244.2.182', containerStatuses: [ { name: 'container-1', ready: false, restartCount: 3 } ] } } | 0 ms |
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
| Passed | renderer.unit.test.ts: renderer pure helpers columnsFor defines columns for nodes | 0 ms |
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
| Passed | renderer.spec.ts: Kube Cluster UI views › Nodes view renders test resources | 646 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Namespaces view renders test resources | 632 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Pods view renders test resources | 535 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Deployments view renders test resources | 544 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › DaemonSets view renders test resources | 495 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › StatefulSets view renders test resources | 503 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › ReplicaSets view renders test resources | 462 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Jobs view renders test resources | 483 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › CronJobs view renders test resources | 475 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › PV view renders test resources | 549 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Storage Class view renders test resources | 500 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Services view renders test resources | 469 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Ingresses view renders test resources | 449 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Service Accounts view renders test resources | 482 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Cluster Roles view renders test resources | 489 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Roles view renders test resources | 454 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Cluster Role Bindings view renders test resources | 450 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Role Bindings view renders test resources | 468 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › ConfigMaps view renders test resources | 492 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Secrets view renders test resources | 495 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › PVCs view renders test resources | 465 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Events view renders test resources | 484 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Dashboard view renders the summary grid | 447 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Settings view renders configuration and CLI paths | 469 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Settings view renders editable saved kubeconfigs | 436 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › Settings opens from Help and the toolbar and persists the kubeconfig path | 806 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › hides zero nav counts until a resource collection loads | 342 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › shows CLI availability in hover tooltips | 555 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › disables and dims the terminal when kubectl is unavailable | 812 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › marks Docker and kind unavailable without disabling the terminal | 679 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › runs kubectl with the selected context and highlights its output | 1.00 s |
| Passed | renderer.spec.ts: Kube Cluster UI views › navigation groups can be collapsed and expanded | 1.09 s |
| Passed | renderer.spec.ts: Kube Cluster UI views › shows container squares while retaining the standard Pod status dot | 370 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › navigates through every left navigation section with complete views | 1.89 s |
| Passed | renderer.spec.ts: Kube Cluster UI views › captures the default interface screenshot | 398 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › captures the dark mode interface screenshot | 389 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › opens and closes the resource inspector | 439 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › sorts a view by clicking a column heading | 449 ms |
| Passed | renderer.spec.ts: Kube Cluster UI views › switches theme and compact density modes | 320 ms |
