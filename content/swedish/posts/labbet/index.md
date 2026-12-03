+++
title = "Hur hemmalabbet är uppbyggt"
date = 2026-11-12T10:00:00+01:00
draft = false
description = "Proxmox, Talos och ett Kubernetes-kluster hemma, utan driftkartan."
tags = ["talos", "kubernetes", "proxmox"]
categories = ["plattform"]
translationKey = "the-lab"
+++

Labbet är ett hemmanät som ska gå att bygga om. Maskinerna är äldre servrar under Proxmox. Ovanpå dem kör Kubernetes på [Talos](https://www.talos.dev): ett litet operativsystem utan SSH och utan skal på noderna. Konfigurationen är deklarativ, och en nod är tänkt att bytas ut snarare än att lagas på plats.

Klusterformen är medvetet enkel. Tre noder är både control plane och worker, så etcd har kvorum utan en extra maskinpark. En fjärde nod är bara worker och bär ett NVIDIA-kort, en Quadro P2000, som Jellyfin använder när något behöver transkodas. Control plane-noderna kör också vanliga arbetslaster. Det är praktiskt i den här skalan, och det är också skälet att tunga jobb helst hamnar på GPU-noden.

Runt klustret finns tre saker som inte är Pods:

- **OPNsense** är brandvägg och gateway, och håller isär näten.
- **TrueNAS** är filerna: media och familjens data, via NFS.
- **Longhorn** är volymerna som ska leva med klustret, till skillnad från NAS-ytan.

Nätet inuti klustret är Cilium. Webbtrafik som ska nås utifrån går genom en Cloudflare-tunnel, så de tjänsterna inte kräver öppna portar hemma. Inne i klustret är det Envoy och Gateway API som pekar ut vilken app som svarar på vilken adress.

Hur ändringar tar sig från Git till de här noderna står i [Git är källan, inte klustret]({{< ref "/posts/gitops/" >}}). Vad hushållet faktiskt använder står i [Vad som kör hemma]({{< ref "/posts/tjansterna/" >}}).
