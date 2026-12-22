<h1 align="center">Sebastian Peters</h1>

<p align="center">
  Infrastructure, Kubernetes, GitOps. A homelab run like production.<br>
  <a href="https://www.seb-it.com">seb-it.com</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes">
  <img src="https://img.shields.io/badge/Talos-FF7300?style=flat-square&logo=talos&logoColor=white" alt="Talos Linux">
  <img src="https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white" alt="Terraform">
  <img src="https://img.shields.io/badge/Argo%20CD-EF7B4D?style=flat-square&logo=argo&logoColor=white" alt="Argo CD">
  <img src="https://img.shields.io/badge/Proxmox-E57000?style=flat-square&logo=proxmox&logoColor=white" alt="Proxmox">
  <img src="https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare">
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS">
</p>

---

## The homelab

A three node Talos Linux cluster at home, every node a control plane node, and
deliberately built from mismatched hardware: a Raspberry Pi 5, a mini PC and a
VM on Proxmox, arm64 next to amd64. Losing any single box keeps etcd quorum and
one Longhorn replica, and every chart has to survive both architectures.

Everything above the machine config is reconciled by Argo CD, App of Apps with
sync waves. Nothing gets deployed by hand, and if it did, Argo would take it
back.

| Layer | What runs there |
| --- | --- |
| Ingress and certs | Traefik, cert-manager with a Cloudflare DNS-01 wildcard |
| Storage | Longhorn, CIFS via csi-driver-smb, backups to a UniFi NAS and to S3 |
| Networking | MetalLB, split-horizon DNS via Blocky, dual stack with IPv6 ULAs |
| Observability | kube-prometheus-stack, Gatus, exporters for Proxmox and UniFi, backup freshness probes |
| Lifecycle | Renovate with automerge, Sealed Secrets, Reloader, Talos and Kubernetes upgrades via tuppr |
| Payload | Home Assistant, Paperless-ngx, Teslamate, Mealie, MovieSheet, an ADS-B feeder, and a few things that just live there |

Everything outside the cluster is Terraform: the Proxmox VM and LXC, the UniFi
network, the public DNS, and the S3 buckets and IAM users behind the offsite
backups.

## Repositories worth a look

**[kubernetes-homelab](https://github.com/Nebu2k/kubernetes-homelab)**
The full cluster as code. Talos machine configs via talosctl, Argo CD App of
Apps, 35 applications ordered by sync wave, secrets sealed into the repo,
dependency updates automerged by Renovate.

**[homelab-terraform](https://github.com/Nebu2k/homelab-terraform)**
Six independent root modules for Proxmox, UniFi, Cloudflare, the website zones,
AWS and the Argo CD bootstrap. One state file each, the two remote state lookups
documented along with the apply order they imply.

**[moviesheet](https://github.com/Nebu2k/moviesheet)**
What our household watched, with whom and how everyone liked it: watchlists
per person, suggestions that say why, age limits for the kids, a review of
each year and an import of the Netflix history. Python standard library and
SQLite, in German and English. The cluster pulls it as a remote kustomize base
pinned to a release tag, so the public repo carries no family data. An iOS app
that connects to it or runs on its own is in the works.

**[networkkeeper](https://github.com/Nebu2k/networkkeeper)**
Keeps macOS network drives mounted. Reconnects within seconds of a VPN coming
up, takes credentials from the Keychain, and stops itself after a failed
password so it can never lock out an AD account. SMB, AFP and NFS.

**[kicktipp-transfer](https://github.com/Nebu2k/kicktipp-transfer)**
Copies football predictions between Kicktipp rounds, across accounts. Matches
games by kickoff and teams rather than internal IDs, then verifies the result.

## Also in the toolbox

Python, Go, Bash for the glue. TypeScript and Astro for the websites, shipped on
Cloudflare Workers. Swift and SwiftUI for a handful of iOS apps that started as
a way to score card games at the kitchen table.

<p align="center">
  <sub>Every repo here is the real thing, running right now. Nothing is a demo.</sub>
</p>
