# Windows Server 2025 Golden Image on OpenShift Virtualization (CI/CD)

![OpenShift](https://img.shields.io/badge/OpenShift-5.0-EE0000?logo=redhatopenshift&logoColor=white)
![OpenShift Virtualization](https://img.shields.io/badge/OpenShift%20Virtualization-5.0-EE0000?logo=redhat&logoColor=white)
![Tekton](https://img.shields.io/badge/OpenShift%20Pipelines-Tekton-FD495C?logo=tekton&logoColor=white)
![Argo CD](https://img.shields.io/badge/GitOps-Argo%20CD-EF7B4D?logo=argo&logoColor=white)
![Windows Server 2025](https://img.shields.io/badge/Windows%20Server-2025-0078D4?logo=windows&logoColor=white)

Build a patched, generalized **Windows Server 2025** golden image on **OpenShift Virtualization** with one command, and keep everything that defines it in Git.

> 📖 **Full step-by-step guide with screenshots:**
> **[Windows Golden Image on OpenShift Virtualization with CI/CD](https://kdinesh.in/windows-golden-image-openshift-virtualization-cicd/)**
>
> This README explains the files and how to adapt them. Follow the blog post for the complete walkthrough, from installing the operators to logging in to your first VM.

---

## Contents

- [What you get](#what-you-get)
- [How it works](#how-it-works)
- [Repository layout](#repository-layout)
- [Prerequisites](#prerequisites)
- [Quick start](#quick-start)
- [What each file does](#what-each-file-does)
- [Adapting it to your environment](#adapting-it-to-your-environment)
- [Rebuilding, rolling back and cleaning up](#rebuilding-rolling-back-and-cleaning-up)
- [Use cases](#use-cases)
- [Troubleshooting](#troubleshooting)

---

## What you get

| | |
|---|---|
| **Operating system** | Windows Server 2025 Standard (Desktop Experience) |
| **Drivers** | VirtIO storage and network drivers, installed during setup |
| **Guest agent** | QEMU guest agent, so OpenShift shows the VM's IP, hostname and OS |
| **Generalized** | Sysprep runs at the end of the build, so every VM gets its own SID and name |
| **Disk size** | C: grows automatically to fill whatever disk size you pick for a VM |
| **Published as** | A bootable volume you can select in the OpenShift console |
| **Build time** | About 35–60 minutes, unattended |

---

## How it works

There are two paths. **Configuration** lives in Git, and Argo CD keeps it in the cluster. **Builds** are started on demand: each run reads the answer file, installs Windows from the ISO and leaves a new bootable volume behind.

```mermaid
flowchart LR
    subgraph CONFIG["Configuration path (GitOps)"]
        A["GitHub repo<br/>gitops/"] --> B["Argo CD<br/>auto-sync"]
        B --> C["win-images project<br/>answer-file ConfigMap<br/>clone access"]
    end

    subgraph BUILD["Build path (OpenShift Pipelines)"]
        D["Web server<br/>Windows ISO over HTTP"] --> E["PipelineRun<br/>builds/win2k25-installer.yaml"]
        E --> F["Bootable volume<br/>golden disk, one per build"]
        F --> G["VMs<br/>in allowed projects"]
    end

    C -.->|answer file read by each build| E
```

Inside one build, Red Hat's `windows-efi-installer` pipeline runs these tasks:

| # | Task | What happens |
|---|---|---|
| 1 | `import-autounattend-configmaps` | Loads the pipeline's own example answer files (removed again at the end) |
| 2 | `import-win-iso` | Downloads the ISO from your web server into a temporary volume |
| 3 | `create-vm-root-disk` | Creates the empty disk that becomes the golden image |
| 4 | `modify-windows-iso-file` | Replaces the ISO boot loader so it boots without "press any key" |
| 5 | `create-vm` | Starts an installer VM with the ISO, the VirtIO drivers and **your** answer file |
| 6 | `wait-for-vmi-status` | Waits while Windows installs, runs `post-install.ps1`, runs sysprep and shuts down |
| 7 | `create-datasource` | Publishes the disk as a bootable volume named after `baseDvName` |
| 8 | cleanup tasks | Deletes the installer VM, the temporary ISO volume and the imported example answer files |

---

## Repository layout

```
w25goldenimage/
├── README.md
└── windows-golden-image/
    ├── builds/
    │   └── win2k25-installer.yaml        # PipelineRun: you start this for every build
    └── gitops/                           # Argo CD keeps these in the cluster
        ├── kustomization.yaml            # list of files Argo CD applies
        ├── autounattend-configmap.yaml   # Windows answer file + post-install script
        └── clone-access.yaml             # which projects may create VMs from the image
```

`builds/` is **not** synced by Argo CD. A PipelineRun is a one-off job, so you create it yourself with `oc create`.

---

## Prerequisites

Have these in place **before** you run anything:

- [ ] OpenShift 4.17 or later (tested on **OpenShift 5.0**) and `cluster-admin` access
- [ ] **OpenShift Virtualization** installed, with the HyperConverged instance created
- [ ] **Red Hat OpenShift Pipelines** installed (1.21 or later; tested on 1.24)
- [ ] **Red Hat OpenShift GitOps** installed (tested on 1.22)
- [ ] **Storage configured** with a default StorageClass (for example ODF or LVM Storage)
- [ ] Roughly **25 GB free storage** and **8 GiB free memory** for each build
- [ ] A **jump box or bastion host** with `oc` and `git`
- [ ] A **web server** reachable from the cluster nodes that serves the **English (United States) Windows Server 2025 ISO** over HTTP

Quick checks:

```bash
oc get csv -A | grep -E 'kubevirt-hyperconverged|openshift-pipelines|gitops' | sort -u -k2,2
oc get storageclass                         # one class should show (default)
oc get vmcp | grep windows.2k25.virtio      # preference used by this repo
oc get vmcf | grep u1.large                 # instance type used for VMs
```

---

## Quick start

> The [blog post](https://kdinesh.in/windows-golden-image-openshift-virtualization-cicd/) shows each of these steps with screenshots.

**1. Fork this repository** into your own GitHub account (or copy it to your own Git server), then clone your copy on the bastion host:

```bash
git clone https://github.com/<your-account>/w25goldenimage.git
cd w25goldenimage/windows-golden-image
```

**2. Set your ISO link** in `builds/win2k25-installer.yaml`, then commit and push:

```yaml
    - name: winImageDownloadURL
      value: http://<web-server>/iso/<windows-server-2025>.iso
```

**3. Create the project** and let Argo CD manage it:

```bash
oc new-project win-images
oc label namespace win-images argocd.argoproj.io/managed-by=openshift-gitops
oc get sa pipeline -n win-images            # created automatically by OpenShift Pipelines
```

**4. Create the Argo CD application** (Argo CD UI → **+ NEW APP**):

| Field | Value |
|---|---|
| Application Name | `windows-golden-image` |
| Project Name | `default` |
| Sync Policy | Automatic, **Prune Resources** ticked |
| Repository URL | `https://github.com/<your-account>/w25goldenimage.git` |
| Revision | `main` |
| Path | `windows-golden-image/gitops` |
| Cluster URL | `https://kubernetes.default.svc` |
| Namespace | `win-images` |

Wait until it shows **Healthy** and **Synced**, then check:

```bash
oc get cm windows2k25-autounattend-custom -n win-images
oc get rolebinding allow-clone-to-default -n win-images
oc get clusterrole datavolume-cloner
```

**5. Start the build:**

```bash
oc create -f builds/win2k25-installer.yaml
oc get pipelinerun -n win-images -w
```

**6. Create a VM.** When the run shows `Succeeded`, go to **Virtualization → VirtualMachines → Create VirtualMachine**, choose **Microsoft Windows** / `windows.2k25.virtio`, set the volume project to **All projects**, and select the new bootable volume. Set the disk size you want under **Customization → Storage**.

---

## What each file does

### `builds/win2k25-installer.yaml`: the build

A Tekton **PipelineRun** that starts Red Hat's official `windows-efi-installer` pipeline from the `redhat-pipelines` catalog (resolved from Artifact Hub when the run starts, so you won't see it under *Pipelines → Pipelines*).

| Parameter | Default in this repo | What it means |
|---|---|---|
| `winImageDownloadURL` | `http://<web-server>/iso/...` | Where the pipeline downloads the ISO from. Must be reachable from the cluster nodes |
| `acceptEula` | `"true"` | You accept the Microsoft license. With `false` the pipeline stops at its first task |
| `preferenceName` | `windows.2k25.virtio` | VM preference for the installer VM and the bootable volume |
| `autounattendConfigMapName` | `windows2k25-autounattend-custom` | Name of **your** answer-file ConfigMap. Must match the name in `gitops/autounattend-configmap.yaml` |
| `isoDVName` | `win2k25-iso` | Temporary volume for the ISO; deleted at the end |
| `baseDvName` | for example `win2k25-2026-12` | Name of the golden disk **and** the bootable volume. **Must be new for every build** |
| `baseDvNamespace` | `win-images` | Project where the golden disk is stored |
| `version` (pipelineRef) | `"5.0"` | Pipeline version in the catalog. Match your OpenShift Virtualization version, for example `"4.20"` on 4.20 |

There is deliberately **no `taskRunSpecs` block**. Red Hat's example sets `fsGroup: 107` / `runAsUser: 107`, but the default `restricted-v2` security policy refuses those IDs and the run fails with `PodAdmissionFailed`. Without the block, OpenShift assigns the IDs and the task works.

### `gitops/autounattend-configmap.yaml`: what goes into Windows

A ConfigMap named **`windows2k25-autounattend-custom`** with two files.

**`autounattend.xml`**, the Windows Setup answer file:

| Setting | Value | Why |
|---|---|---|
| Language and keyboard | `en-US` | Matches the English (United States) ISO |
| VirtIO drivers | `E:\viostor\2k25\amd64`, `E:\NetKVM\2k25\amd64` | Lets Setup see the virtual disk and network |
| Disk layout | EFI 100 MB, MSR 16 MB, C: rest of the disk | Standard UEFI layout |
| Edition | `/IMAGE/INDEX` = `2` | Windows Server 2025 **Standard (Desktop Experience)** |
| EULA | `<AcceptEula>true</AcceptEula>` | Setup runs without stopping |
| Final pass | Audit mode → `post-install.ps1` → sysprep `/generalize /oobe` → shutdown | The shutdown tells the pipeline the build is done |

**`post-install.ps1`** runs once in audit mode, as Administrator:

1. Installs the **VirtIO guest tools** (`virtio-win-gt-x64.msi`)
2. Installs the **QEMU guest agent**
3. Renames `C:\Windows\Panther\unattend.xml`, so cloned VMs don't reuse the build answer file and loop back into audit mode
4. Removes the **recovery partition** that Setup places after C: and extends C: (WinRE is moved into `C:\Windows`, following Microsoft KB5028997)
5. Writes `C:\Windows\Setup\Scripts\SetupComplete.cmd`, which **extends C: on the first boot of every cloned VM** (log: `C:\Windows\Setup\Scripts\extend-c.log`)
6. Ejects the answer-file CD so sysprep doesn't pick it up

> ⚠️ **Keep the `-custom` name.** The pipeline brings its own example ConfigMaps called `windows11-autounattend`, `windows2k22-autounattend`, `windows10-efi-autounattend` and `windows2k25-autounattend`. If your ConfigMap uses one of those names, the pipeline's example replaces it during the build, and you get its defaults (for Server 2025: **Server Core**).

### `gitops/clone-access.yaml`: who can use the image

The image lives in `win-images`. Creating a VM in another project means cloning across projects, which OpenShift only allows with permission. This file creates:

- a ClusterRole **`datavolume-cloner`** (`datavolumes/source` in `cdi.kubevirt.io`)
- a RoleBinding **`allow-clone-to-default`** in `win-images` for the `default` service account of the **`default`** project

VMs created inside `win-images` itself don't need it.

### `gitops/kustomization.yaml`

Lists the files Argo CD applies. If you add a file to `gitops/`, add it here too, or Argo CD ignores it.

---

## Adapting it to your environment

### Use your own ISO location
Change `winImageDownloadURL` in `builds/win2k25-installer.yaml`. Any HTTP server works (Apache, nginx, Nexus, Artifactory, object storage with an HTTP link). Plain HTTP is simplest; HTTPS with a self-signed certificate can make the import fail. Check the link from inside the cluster first:

```bash
oc run iso-check -n default --rm -it --restart=Never \
  --image=registry.access.redhat.com/ubi9/ubi-minimal -- \
  curl -sI http://<web-server>/iso/<windows-server-2025>.iso
```

### Pick a different edition
Edit the index in `gitops/autounattend-configmap.yaml`:

```xml
<Key>/IMAGE/INDEX</Key>
<Value>2</Value>
```

On the Microsoft Windows Server 2025 ISO the indexes are:

| Index | Edition |
|---|---|
| 1 | Standard (Server Core) |
| 2 | Standard (Desktop Experience) ← default |
| 3 | Datacenter (Server Core) |
| 4 | Datacenter (Desktop Experience) |

Indexes can differ between ISOs. Check yours on any Linux host:

```bash
sudo mount -o loop,ro <windows-server-2025>.iso /mnt
wiminfo /mnt/sources/install.wim | grep -E '^(Index|Name)'
sudo umount /mnt
```

### Add a product key
For licensed media, put the key in `autounattend.xml`:

```xml
<ProductKey>
  <Key>XXXXX-XXXXX-XXXXX-XXXXX-XXXXX</Key>
  <WillShowUI>Never</WillShowUI>
</ProductKey>
```

Evaluation ISOs work without a key but expire after 180 days.

### Install your own software or settings
Add PowerShell to `post-install.ps1`, **after the QEMU guest agent line and before the `# Eject CD` line**, keeping the same 4-space indentation. Example:

```powershell
    # Enable Remote Desktop
    Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name fDenyTSConnections -Value 0
    Enable-NetFirewallRule -DisplayGroup 'Remote Desktop'
```

Anything that downloads files needs the installer VM to reach that location over the network.

### Let more projects use the image
Copy the RoleBinding in `gitops/clone-access.yaml`, change `metadata.name` and the subject's `namespace`, and commit:

```yaml
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: allow-clone-to-app-team
  namespace: win-images
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: datavolume-cloner
subjects:
  - kind: ServiceAccount
    name: default
    namespace: app-team
```

### Use a different project name
Replace `win-images` everywhere: in `builds/win2k25-installer.yaml` (`metadata.namespace` and `baseDvNamespace`), in both `gitops/` YAML files, and in the Argo CD application's destination. Label the new project with `argocd.argoproj.io/managed-by=openshift-gitops`.

### Run on OpenShift 4.x
Set the pipeline `version` to your OpenShift Virtualization version, for example `"4.20"`. The available versions are listed on [Artifact Hub](https://artifacthub.io/packages/tekton-pipeline/redhat-pipelines/windows-efi-installer).

---

## Rebuilding, rolling back and cleaning up

**Rebuild** (for example after Patch Tuesday, or after changing the answer file):

1. Change `baseDvName` in `builds/win2k25-installer.yaml` to a new name, for example `win2k25-2027-01`, and commit.
2. If you changed anything in `gitops/`, wait for Argo CD to show **Synced**.
3. On the bastion host:

   ```bash
   cd w25goldenimage && git pull
   cd windows-golden-image/builds
   oc create -f win2k25-installer.yaml
   ```

4. Test one VM from the new bootable volume before telling others to use it.

**Roll back:** older images stay as bootable volumes, so just pick the previous one. To undo an answer-file change, revert the commit and rebuild.

**Clean up** old images, keeping the last two or three:

```bash
oc get dv,datasource -n win-images
oc delete datasource <old-name> -n win-images
oc delete dv <old-name> -n win-images
```

---

## Use cases

| Use case | How this repo helps |
|---|---|
| **Monthly patching** | New ISO or new build after Patch Tuesday; teams pick the newest bootable volume |
| **Standard build for app teams** | Every Windows VM starts from the same tested image, with drivers and guest agent already in |
| **Several editions** | Copy the ConfigMap under a new name (for example `windows2k25-dc-autounattend-custom`, index 4), add it to `kustomization.yaml`, and copy the build file with that name and its own `baseDvName` |
| **Dev, test and DR clusters** | Point Argo CD on each cluster at the same repo, then run the build there; every cluster gets an identical image |
| **VMware migration landing zone** | Ready-made Windows template for workloads rebuilt on OpenShift Virtualization |
| **Audit and compliance** | Every change to the image is a Git commit with author, date and diff |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| VM boots to **Server Core** (text-only logon) | The answer file used one of the pipeline's own names, so the example was used instead | Keep `windows2k25-autounattend-custom`, and make `autounattendConfigMapName` match it |
| `modify-windows-iso-file` → `PodAdmissionFailed`, *"107 is not an allowed group"* | `taskRunSpecs` with `fsGroup`/`runAsUser: 107` was added | Remove the `taskRunSpecs` block |
| VM in another project fails: *"insufficient permissions in clone source namespace win-images"* | The project has no clone permission | Add a RoleBinding for it in `clone-access.yaml` |
| `import-win-iso` fails | The ISO link isn't reachable from the cluster | Test with the `oc run iso-check` command above |
| `modify-windows-iso-file` fails while running | The ISO has no `efisys_noprompt.bin` | Use the official Microsoft ISO |
| PipelineRun fails at once with a resolver error | Wrong pipeline `version` | Use a version listed on Artifact Hub that matches your cluster |
| Setup stops on a screen in the installer VM | Edition index or driver paths don't match the ISO | Check the index with `wiminfo`; open the VM console |
| C: is smaller than the VM disk | Image built before the auto-extend change | Rebuild with the current `post-install.ps1`; on that VM, check `C:\Windows\Setup\Scripts\extend-c.log` |
| Argo CD **OutOfSync** with a permission error | The project isn't labelled for Argo CD, or a ClusterRole can't be created | Label the project; if needed, run `oc apply -f gitops/clone-access.yaml` once |

Useful commands:

```bash
PR=$(oc get pipelinerun -n win-images --sort-by=.metadata.creationTimestamp -o name | tail -1 | cut -d/ -f2)
oc get taskrun -n win-images -l tekton.dev/pipelineRun=$PR \
  -o custom-columns=TASK:.metadata.labels.tekton\\.dev/pipelineTask,STATUS:.status.conditions[0].reason
tkn pipelinerun logs -f --last -n win-images
```

---

## References

- 📖 Blog post with screenshots: [Windows Golden Image on OpenShift Virtualization with CI/CD](https://kdinesh.in/windows-golden-image-openshift-virtualization-cicd/)
- Red Hat docs: *Managing virtual machines with OpenShift Pipelines*, in the OpenShift Virtualization documentation
- Pipeline source and example answer files: [kubevirt/kubevirt-tekton-tasks](https://github.com/kubevirt/kubevirt-tekton-tasks/tree/main/release/pipelines/windows-efi-installer)
- Recovery partition procedure: [Microsoft KB5028997](https://support.microsoft.com/help/5028997)

---

<p align="center">
  Built and tested on OpenShift 5.0 · OpenShift Virtualization 5.0 · OpenShift Pipelines 1.24 · OpenShift GitOps 1.22<br/>
  If this helped you, ⭐ the repo and share the <a href="https://kdinesh.in/windows-golden-image-openshift-virtualization-cicd/">blog post</a>.
</p>
