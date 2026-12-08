---
tags: [skill-creator]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

humanisera den här innan jag postar i #gaugely

*atlas-portal: 7 team äger samma repo – hur ska vi räkna?*

*Problemet:* atlas-portal ägs av 7 team i Catalog: DevOps, Management, Team Asset, Team Customer, Team Financial, Team Frontend Sweden och Team Platform Support. Ett repo med fler än en ägare hamnar idag på “Unassigned” för PR-flöde och DORA. Därför har de 7 teamen inga PR- eller DORA-värden alls, och det är ett stort repo (ca 2 400 mergade PR:er på 4 veckor). SonarCloud visar redan hela repots värde på alla 7.

*Förslag:*
1. *En ägare:* vi ger repot ett enda team. Det teamet får alla värden, de andra 6 inga. Ingen kod behövs.
2. *Delat repo:* alla 7 visar repots hela värde, med en märkning “delat repo, 7 ägare”. Samma regel som SonarCloud har. Minst kodändring (2–3 PR:er), men alla 7 visar exakt samma siffror. 
3. *Per PR-författare:* varje team får PR:erna som deras egna medlemmar öppnat. Mer rättvist för PR-flöde, men ger inga DORA-värden (en deploy har ingen författare).
4. *Via Jira-nyckel:* matcha PR:er mot teamens Jira-projekt via branch-namn eller titel. Mest exakt, men störst jobb (4–5 PR:er) och bara 4 av 7 team har ett Jira-projekt.
Byggare-chatten rekommenderar 2 nu och att vi mäter 4 senare. En sidofråga: ska Management verkligen vara ägare? Det är inte ett P&E-team.

Vad tror ni? :pray:

