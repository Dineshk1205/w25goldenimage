# Windows Server 2025 golden image (OpenShift 5.0)

- `gitops/` – synced by Argo CD (RoleBinding + Server 2025 answer file ConfigMap)
- `builds/` – PipelineRun for the official windows-efi-installer pipeline (run with `oc create -f`)

Edition: Windows Server 2025 Standard (Desktop Experience), install.wim index 2.

