+++
title = "Vad som kör hemma"
date = 2026-12-03T10:00:00+01:00
draft = false
description = "Media, filer, en gemensam inloggning och verktygen runt dem. Utan adresslistan."
tags = ["media", "authentik", "nextcloud"]
categories = ["hemma"]
translationKey = "services"
+++

Plattformen är stabil nog att användas på riktigt. Det som syns till vardags är inte Talos, utan ett fåtal tjänster med olika jobb.

**Media.** Sök, bevakning och hämtning hänger ihop i en kedja: Prowlarr hittar, Sonarr, Radarr och Lidarr bevakar, och det som laddas ner packas upp innan Jellyfin får veta att biblioteket ändrats. Film och serier finns i mer än en kvalitet, med stramare regler för den tyngre varianten. Uppspelning som behöver transkodas hamnar på noden med Quadro P2000. Önskemål från hushållet går via Seerr, undertexter via Bazarr.

**Inloggning.** Authentik är den gemensamma identiteten. Flerfaktor är obligatorisk, med engångskod eller säkerhetsnyckel. En del appar frågar Authentik själva via OpenID Connect, till exempel panelen, wikin och molnfilerna. Andra, framför allt mediaverktygen, stoppas i gatewayen innan de ens ser begäran.

**Filer.** Nextcloud är hushållets fillagring. Själva filerna ligger på NAS:en. Databasen och appens egen konfiguration ligger på klusterlagring. Inloggningen är samma Authentik-konto, och grupperna följer med därifrån. Kontorspaketet i webbläsaren är medvetet senarelagt.

**Runtomkring.** En startsida samlar länkarna. Dokumentation som ska överleva ett minnesfel ligger som markdown i Git och läses i en wiki bakom samma inloggning. Det finns också en enkel inventering av saker i hemmet, och mätvärden plus tillgänglighet så att ett tyst fel syns innan någon märker det i soffan. Loggar samlas vid sidan av klustret, så att en omstart inte tar med sig historiken.

Adresser, återställning och hur en enskild app är installerad hör hemma i driftanteckningarna, inte här. Hur maskinerna sitter ihop står i [Hur hemmalabbet är uppbyggt]({{< ref "/posts/labbet/" >}}), och varför Git får sista ordet i [Git är källan, inte klustret]({{< ref "/posts/gitops/" >}}).
