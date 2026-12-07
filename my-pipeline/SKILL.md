---
name: my-pipeline
description: Orchestratore del ciclo di vita di una storia, da usare dall'inizio alla fine: esegue in ordine my-plan, poi my-tdd, poi la review (my-review, che include anche la review avversativa con subagents), poi my-retro; alla conferma dell'utente che il merge è avvenuto, esegue my-release. Tutto in sequenza senza chiedere permesso a ogni step: una sola domanda finale se resta un blocco.
---

# Pipeline — orchestrare l'intero ciclo di una storia

Usa questa skill quando l'utente chiede di portare una storia dall'idea alla
release. Carica le altre skill nell'ordine e **senza chiedere permesso a ogni
step** (sono azioni reversibili o già autorizzate). Un'unica domanda finale,
solo se resta un blocco che solo l'utente può sciogliere.

## Ordine delle fasi

1. **my-plan** — branch da master aggiornato, issue letta, ambiente verificato,
   prerequisiti, piano salvato in `docs/piano-<storia>.md` senza commit.
2. **my-tdd** — test rossi prima del codice, implementazione, copertura
   non-happy + cross-user sugli endpoint, push del branch e PR con test plan
   nel body, test plan manuale eseguito dopo la PR.
3. **review** — carica `my-review` e seguila: prima la sua parte adversarial
   (4 subagents in parallelo sul diff: idiomaticità del linguaggio, duplicazioni,
   linter/convenzioni, copertura test senza duplicati; report unico per severità),
   poi la verifica di chiusura (allineamento descrizione PR ↔ codice del branch,
   test manuali con output, workaround in PR).
4. **my-retro** — registra subito in memoria persistente fatti verificati e
   correzioni (un file per fatto + riga in MEMORY.md); se emergono miglioramenti
   alle skill, PR su questo repo.
5. **my-release, solo alla conferma dell'utente che il merge è avvenuto** — mai
   fare merge da soli: il merge lo decide ed esegue l'utente. Alla sua conferma,
   carica `my-release`: tag semver + GitHub release in autonomia.

## Report finale

Unico: stato di ogni fase, finding della review per severità, test manuali con
output, voci di memoria aggiunte e — se il merge è confermato — tag e release
creati.

## Anti-pattern

- Chiedere conferma a ogni fase.
- Fare merge o release senza la conferma esplicita dell'utente sul merge.
- Saltare la retro perché "tanto era tutto ok".
