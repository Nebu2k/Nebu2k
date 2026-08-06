<h1 align="center">Sebastian Peters</h1>

<p align="center">
  Infrastructure, Kubernetes, GitOps. A homelab run like production.<br>
  <a href="https://www.seb-it.com">seb-it.com</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes">
  <img src="https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white" alt="Terraform">
  <img src="https://img.shields.io/badge/Argo%20CD-EF7B4D?style=flat-square&logo=argo&logoColor=white" alt="Argo CD">
  <img src="https://img.shields.io/badge/Proxmox-E57000?style=flat-square&logo=proxmox&logoColor=white" alt="Proxmox">
  <img src="https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare">
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS">
</p>

---

## The homelab

A five node K3s cluster at home, deliberately built from mismatched hardware:
Raspberry Pis, a mini PC and VMs on Proxmox, arm64 next to amd64. No single box
can take the cluster down, and every chart has to survive both architectures.

Everything above the control plane is reconciled by Argo CD, App of Apps with
sync waves. Nothing gets deployed by hand, and if it did, Argo would take it
back.

| Layer | What runs there |
| --- | --- |
| Ingress and certs | Traefik, cert-manager with a Cloudflare DNS-01 wildcard |
| Storage | Longhorn, CIFS via csi-driver-smb, backups to a UniFi NAS |
| Networking | MetalLB, split-horizon DNS via Blocky, dual stack with IPv6 ULAs |
| Observability | kube-prometheus-stack, Gatus, Beszel, exporters for Proxmox and UniFi |
| Lifecycle | Renovate with automerge, system-upgrade-controller, Kured, Sealed Secrets |
| Payload | Home Assistant, Paperless-ngx, Teslamate, and a few things that just live there |

Everything outside the cluster is Terraform: the Proxmox VMs, the public DNS,
and the S3 buckets and IAM users behind the offsite backups.

## Repositories worth a look

**[kubernetes-homelab](https://github.com/Nebu2k/kubernetes-homelab)**
The full cluster as code. Argo CD App of Apps, 25+ applications ordered by sync
wave, secrets sealed into the repo, dependency updates automerged by Renovate.

**[homelab-terraform](https://github.com/Nebu2k/homelab-terraform)**
Three independent root modules for Proxmox, Cloudflare and AWS. Separate state
files, no cross stack lookups, coupling documented instead of encoded.

**[networkkeeper](https://github.com/Nebu2k/networkkeeper)**
Keeps macOS network drives mounted. Reconnects within seconds of a VPN coming
up, takes credentials from the Keychain, and stops itself after a failed
password so it can never lock out an AD account. SMB, AFP and NFS.

**[kicktipp-transfer](https://github.com/Nebu2k/kicktipp-transfer)**
Copies football predictions between Kicktipp rounds, across accounts. Matches
games by kickoff and teams rather than internal IDs, then verifies the result.

## Also in the toolbox

Python, Go, Bash for the glue. TypeScript and Astro for the websites, shipped on
Cloudflare. Swift and SwiftUI for a handful of iOS apps that started as a way to
score card games at the kitchen table.

<p align="center">
  <sub>Every repo here is the real thing, running right now. Nothing is a demo.</sub>
</p>
