+++
title = "How the homelab is put together"
date = 2026-11-12T10:00:00+01:00
draft = false
description = "Proxmox, Talos, and a Kubernetes cluster at home, without the operations map."
tags = ["talos", "kubernetes", "proxmox"]
categories = ["platform"]
translationKey = "the-lab"
+++

The lab is a home network that should be possible to rebuild. The machines are older servers under Proxmox. On top of them, Kubernetes runs on [Talos](https://www.talos.dev): a small operating system with no SSH and no shell on the nodes. Configuration is declarative, and a node is meant to be replaced rather than repaired in place.

The cluster shape is deliberately small. Three nodes are both control plane and worker, so etcd has a quorum without a larger fleet. A fourth node is only a worker and carries an NVIDIA card, a Quadro P2000, which Jellyfin uses when something needs transcoding. The control-plane nodes also run ordinary workloads. That is practical at this size, and it is why heavy jobs are preferred on the GPU node.

Three things around the cluster are not Pods:

- **OPNsense** is the firewall and gateway, and keeps the networks apart.
- **TrueNAS** is the files: media and the household's data, over NFS.
- **Longhorn** is the volumes that should live with the cluster, as opposed to the NAS.

Inside the cluster the network is Cilium. Web traffic that should be reachable from outside goes through a Cloudflare tunnel, so those services do not need open ports at home. Inside the cluster, Envoy and the Gateway API decide which app answers which name.

How a change gets from Git onto these nodes is in [Git is the source of truth]({{< ref "/posts/gitops/" >}}). What the household actually uses is in [What runs at home]({{< ref "/posts/what-runs/" >}}).
