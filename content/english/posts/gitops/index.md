+++
title = "Git is the source of truth"
date = 2026-11-26T10:00:00+01:00
draft = false
description = "Flux keeps the homelab aligned with the repository, and manual edits do not get to become the truth."
tags = ["flux", "gitops", "kubernetes"]
categories = ["operations"]
translationKey = "gitops"
+++

The lab starts from [onedr0p/cluster-template](https://github.com/onedr0p/cluster-template): Talos, Flux, and one directory per app. The template is not the point. The point is that six months later it should be possible to see why something is the way it is, without digging through a live cluster.

Flux reads Git about once a minute. When the cluster and the repository disagree, Git wins. A manual `kubectl` edit is a loan, not a decision. The same applies to Helm: uninstalling a release by hand often leaves volumes behind, and Flux then recreates the app into an awkward state.

Every app follows the same shape. A Flux kustomization points at a directory, and that directory holds the Helm release, any volumes, and a reference to secrets. Secrets that belong to the cluster live encrypted in Git. Secrets that belong to the apps are pulled from a password manager into the cluster, instead of being pasted into manifests.

Three rules are enough as a compass:

1. Automate what is supposed to stay.
2. Write down why, including the mistakes.
3. If the cluster disappears, Git should be enough to build it again.

The machines are described in [How the homelab is put together]({{< ref "/posts/the-lab/" >}}). The services those rules apply to are described in [What runs at home]({{< ref "/posts/what-runs/" >}}).
