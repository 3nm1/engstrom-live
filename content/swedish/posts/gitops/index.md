+++
title = "Git är källan, inte klustret"
date = 2026-11-26T10:00:00+01:00
draft = false
description = "Flux håller hemmalabbet i nivå med repot, och manuella ändringar får inte bli sanningen."
tags = ["flux", "gitops", "kubernetes"]
categories = ["drift"]
translationKey = "gitops"
+++

Labbet utgår från [onedr0p/cluster-template](https://github.com/onedr0p/cluster-template): Talos, Flux och en katalog per app. Poängen är inte mallen i sig. Poängen är att ett halvår senare ska det gå att se varför något är som det är, utan att gräva i ett levande kluster.

Flux läser Git ungefär varje minut. Om klustret och repot inte stämmer överens vinner Git. En manuell `kubectl`-ändring är därför ett lån, inte ett beslut. Samma sak gäller Helm: att avinstallera en release för hand lämnar ofta kvar volymer och ett läge som Flux sedan återskapar snett.

Varje app följer samma mönster. En Flux-kustomization pekar på en katalog, och i den ligger Helm-releasen, eventuella volymer och en referens till hemligheter. Hemligheter som hör till klustret ligger krypterade i Git. Hemligheter som hör till apparna hämtas från en lösenordshanterare in i klustret, i stället för att klistras in i manifest.

Tre regler räcker som kompass:

1. Automatisera det som ska finnas kvar.
2. Skriv ner varför, inklusive misstagen.
3. Om klustret försvinner ska Git räcka för att bygga upp det igen.

Formen på maskinerna beskrivs i [Hur hemmalabbet är uppbyggt]({{< ref "/posts/labbet/" >}}). Tjänsterna som reglerna gäller beskrivs i [Vad som kör hemma]({{< ref "/posts/tjansterna/" >}}).
