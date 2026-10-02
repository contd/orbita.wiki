# Test reports: run 37

Trigger: push

Ref: v2.9.1

Commit: [87806feafb322d87b38881ead0df1c567cf6709d](https://github.com/contd/orbita/commit/87806feafb322d87b38881ead0df1c567cf6709d)

- [GitHub Actions run](https://github.com/contd/orbita/actions/runs/37073488695)

# Automated Test Reports

## Unit Tests

**Total:** 79 (Passed: 79 | Failed: 0 | Flaky: 0 | Skipped: 0)

| Status | Test | Duration |
| --- | --- | ---: |
| Passed | aboutpage.unit.test.ts: About page renders a loading placeholder until metadata is available | 3 ms |
| Passed | aboutpage.unit.test.ts: About page renders and escapes application metadata | 1 ms |
| Passed | aboutpage.unit.test.ts: About page loads metadata and rerenders while the About view remains active | 2 ms |
| Passed | aboutpage.unit.test.ts: About page falls back to safe metadata when loading fails | 1 ms |
| Passed | aboutpage.unit.test.ts: About page binds the back button to the navigation callback | 10 ms |
| Passed | brand-icons.unit.test.ts: generated brand icons replaces the favicon and app icons from the brand-mark SVG | 162 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers parses kubectl command aliases: k get pods | 3 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers parses kubectl command aliases: kubectl get pods -n "blue team" | 1 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers parses kubectl command aliases: k | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers parses kubectl command aliases: kubectl | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers rejects empty commands and context overrides: | 1 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers rejects empty commands and context overrides: | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers rejects empty commands and context overrides: get pods --context prod | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers rejects empty commands and context overrides: k get pods --kubeconfig custom-config | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers objectValue returns { nested: { value: 1 } } | 1 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers objectValue returns { nested: { value: 'two' } } | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers stringValue formats hello | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers stringValue formats undefined | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers metadata and resourceName resolve names | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers metadata and resourceName resolve names | 1 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers resource identity helpers resolve { kind: 'Pod', metadata: { name: 'api', namespace: 'platform', creationTimestamp: '2026-10-02T20:37:58.710Z', labels: { app: 'api', 'app.kubernetes.io/managed-by': 'orbita' } }, spec: { nodeName: 'node-a', restartPolicy: 'Always' }, status: { phase: 'Running', podIP: '10.244.9.137', containerStatuses: [ { name: 'container-1', ready: true, restartCount: +0 }, { name: 'container-2', ready: true, restartCount: +0 } ] } } | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers resource identity helpers resolve { kind: 'Pod', metadata: { name: 'worker', namespace: 'payments', creationTimestamp: '2026-09-30T22:37:58.710Z', labels: { app: 'worker', 'app.kubernetes.io/managed-by': 'orbita' } }, spec: { nodeName: 'node-b', restartPolicy: 'Always' }, status: { phase: 'Pending', podIP: '10.244.3.112', containerStatuses: [ { name: 'container-1', ready: false, restartCount: 3 } ] } } | 1 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers age formats recent and old timestamps | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers age formats recent and old timestamps | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers podReady reports container readiness | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers podReady reports container readiness | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers workloadReady reports replicas | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers workloadReady reports replicas | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers nodePressure reports node readiness | 1 ms |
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
| Passed | renderer.unit.test.ts: renderer pure helpers reads CronJob columns from Kubernetes results | 1 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers reads Persistent Volume columns from Kubernetes results | 1 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers reads Namespace columns from Kubernetes results | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers maps Persistent Volume phases to display status | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers reads StorageClass columns from Kubernetes results | 1 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers escapeHtml escapes unsafe markup | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers escapeHtml escapes unsafe markup | 0 ms |
| Passed | renderer.unit.test.ts: renderer pure helpers formatManifest emits sanitized YAML | 6 ms |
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
| Passed | settingspage.unit.test.ts: Settings page renders saved kubeconfigs and detected executable paths | 4 ms |
| Passed | settingspage.unit.test.ts: Settings page renders saved edits and status feedback | 1 ms |
| Passed | settingspage.unit.test.ts: Settings page loads saved settings and rerenders when complete | 3 ms |
| Passed | settingspage.unit.test.ts: Settings page reports unavailable settings when no API is provided | 1 ms |
| Passed | settingspage.unit.test.ts: Settings page shows validation feedback for an empty search path | 36 ms |


## End-to-End Tests

**Total:** 44 (Passed: 43 | Failed: 0 | Flaky: 0 | Skipped: 1)

| Status | Test | Duration |
| --- | --- | ---: |
| Passed | aboutpage.spec.ts: About page › renders application information from the About menu | 544 ms |
| Passed | aboutpage.spec.ts: About page › returns to the dashboard from About | 452 ms |
| Skipped | demo-video.spec.ts: demo video flow › switches between Pods and Nodes and opens a Pod detail panel | 0 ms |
| Passed | renderer.spec.ts: Orbita views › Nodes view renders test resources | 461 ms |
| Passed | renderer.spec.ts: Orbita views › Namespaces view renders test resources | 469 ms |
| Passed | renderer.spec.ts: Orbita views › Pods view renders test resources | 402 ms |
| Passed | renderer.spec.ts: Orbita views › Deployments view renders test resources | 375 ms |
| Passed | renderer.spec.ts: Orbita views › DaemonSets view renders test resources | 402 ms |
| Passed | renderer.spec.ts: Orbita views › StatefulSets view renders test resources | 390 ms |
| Passed | renderer.spec.ts: Orbita views › ReplicaSets view renders test resources | 399 ms |
| Passed | renderer.spec.ts: Orbita views › Jobs view renders test resources | 424 ms |
| Passed | renderer.spec.ts: Orbita views › CronJobs view renders test resources | 403 ms |
| Passed | renderer.spec.ts: Orbita views › PV view renders test resources | 458 ms |
| Passed | renderer.spec.ts: Orbita views › Storage Class view renders test resources | 448 ms |
| Passed | renderer.spec.ts: Orbita views › Services view renders test resources | 441 ms |
| Passed | renderer.spec.ts: Orbita views › Ingresses view renders test resources | 394 ms |
| Passed | renderer.spec.ts: Orbita views › Service Accounts view renders test resources | 411 ms |
| Passed | renderer.spec.ts: Orbita views › Cluster Roles view renders test resources | 439 ms |
| Passed | renderer.spec.ts: Orbita views › Roles view renders test resources | 417 ms |
| Passed | renderer.spec.ts: Orbita views › Cluster Role Bindings view renders test resources | 472 ms |
| Passed | renderer.spec.ts: Orbita views › Role Bindings view renders test resources | 419 ms |
| Passed | renderer.spec.ts: Orbita views › ConfigMaps view renders test resources | 396 ms |
| Passed | renderer.spec.ts: Orbita views › Secrets view renders test resources | 401 ms |
| Passed | renderer.spec.ts: Orbita views › PVCs view renders test resources | 426 ms |
| Passed | renderer.spec.ts: Orbita views › Events view renders test resources | 370 ms |
| Passed | renderer.spec.ts: Orbita views › Dashboard view renders the summary grid | 388 ms |
| Passed | renderer.spec.ts: Orbita views › summary cards open their matching resource views | 745 ms |
| Passed | renderer.spec.ts: Orbita views › opens the terminal panel from the status bar | 613 ms |
| Passed | renderer.spec.ts: Orbita views › hides zero nav counts until a resource collection loads | 379 ms |
| Passed | renderer.spec.ts: Orbita views › shows CLI availability in hover tooltips | 473 ms |
| Passed | renderer.spec.ts: Orbita views › disables and dims the terminal when kubectl is unavailable | 992 ms |
| Passed | renderer.spec.ts: Orbita views › marks Docker and kind unavailable without disabling the terminal | 608 ms |
| Passed | renderer.spec.ts: Orbita views › runs kubectl with the selected context and highlights its output | 1.35 s |
| Passed | renderer.spec.ts: Orbita views › navigation groups can be collapsed and expanded | 1.05 s |
| Passed | renderer.spec.ts: Orbita views › shows container squares while retaining the standard Pod status dot | 324 ms |
| Passed | renderer.spec.ts: Orbita views › navigates through every left navigation section with complete views | 1.82 s |
| Passed | renderer.spec.ts: Orbita views › captures the default interface screenshot | 292 ms |
| Passed | renderer.spec.ts: Orbita views › captures the dark mode interface screenshot | 310 ms |
| Passed | renderer.spec.ts: Orbita views › opens and closes the resource inspector | 391 ms |
| Passed | renderer.spec.ts: Orbita views › sorts a view by clicking a column heading | 400 ms |
| Passed | renderer.spec.ts: Orbita views › switches theme and compact density modes | 297 ms |
| Passed | settingspage.spec.ts: Settings page › renders configuration and CLI paths | 490 ms |
| Passed | settingspage.spec.ts: Settings page › renders editable saved kubeconfigs | 376 ms |
| Passed | settingspage.spec.ts: Settings page › opens from Help and toolbar and persists kubeconfig changes | 601 ms |
