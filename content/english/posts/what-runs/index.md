+++
title = "What runs at home"
date = 2026-12-03T10:00:00+01:00
draft = false
description = "Media, files, a shared sign-in, and the tools around them. Without the address list."
tags = ["media", "authentik", "nextcloud"]
categories = ["home"]
translationKey = "services"
+++

The platform is stable enough to be used for real. What shows up day to day is not Talos. It is a few services with different jobs.

**Media.** Search, watching, and downloading are one chain: Prowlarr finds, Sonarr, Radarr, and Lidarr watch, and a download is unpacked before Jellyfin is told the library changed. Film and series exist in more than one quality, with stricter rules for the heavier copy. Playback that needs transcoding lands on the node with the Quadro P2000. Requests from the household go through Seerr, subtitles through Bazarr.

**Sign-in.** Authentik is the shared identity. A second factor is required, either a one-time code or a security key. Some apps talk to Authentik themselves with OpenID Connect: the dashboard, the wiki, and the file cloud. Others, mostly the media tools, are stopped at the gateway before they ever see the request.

**Files.** Nextcloud is the household file store. The files themselves live on the NAS. The database and the app's own configuration live on cluster storage. Sign-in is the same Authentik account, and groups come along from there. An office suite in the browser is deliberately postponed.

**Around that.** A start page collects the links. Documentation that should survive a memory lapse lives as markdown in Git and is read in a wiki behind the same sign-in. There is also a simple inventory of things in the house, plus metrics and uptime so a quiet failure shows up before anyone notices it from the sofa. Logs are collected beside the cluster, so a restart does not take the history with it.

Addresses, recovery, and how any single app is installed belong in the operations notes, not here. How the machines fit together is in [How the homelab is put together]({{< ref "/posts/the-lab/" >}}), and why Git gets the last word is in [Git is the source of truth]({{< ref "/posts/gitops/" >}}).
