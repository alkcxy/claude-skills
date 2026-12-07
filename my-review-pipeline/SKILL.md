---
name: my-review-pipeline
description: Orchestratore del ciclo di vita di una storia, da usare dall'inizio alla fine: esegue in ordine my-plan, poi my-tdd, poi la review (my-adversarial-review con i 4 subagents + my-review), poi my-retro; alla conferma dell'utente che il merge è avvenuto, esegue my-release. Tutto in sequenza senza chiedere permesso a ogni step: una sola domanda finale se resta un blocco.
---

# Orchestratore — plan → tdd → review → retro → release

Una sola skill che porta una storia dall'idea al merge e alla release. Esegui
le fasi nell'ordine, senza chiedere conferma a ogni step (sono tutte azioni
reversibili o già autorizzate). Un'unica domanda finale, solo se resta un
blocco che solo l'utente può sciogliere.

## Ordine delle fasi

1. **my-plan** — carica la skill `my-plan` e seguila: branch da master aggiornato,
   issue letta, ambiente verificato, prerequisiti, piano salvato in
   `docs/piano-<storia>.md` senza commit.
2. **my-tdd** — carica `my-tdd` e seguila: test rossi prima del codice,
   implementazione, copertura non-happy + cross-user sugli endpoint, push del
   branch e PR aperta con test plan nel body, test plan manuale eseguito dopo
   la PR.
3. **review** — carica `my-adversarial-review` e seguila: 4 subagents in
   parallelo sul diff (idiomaticità, duplicazioni, linter/convenzioni, copertura
   test senza duplicati), report unico per severità. Poi carica `my-review` e
   applicala: allineamento descrizione PR ↔ codice del branch, test manuali
   eseguiti con output, workaround documentati in PR.
4. **my-retro** — carica `my-retro` e seguila: registra subito in memoria
   persistente i fatti verificati e le correzioni (un file per fatto +
   riga in MEMORY.md); se emerges miglioramenti alle skill, PR su questo repo.
5. **release (solo alla conferma dell'utente)** — mai fare merge da soli: il
   merge lo decide ed esegue l'utente. Quando l'utente conferma che il merge
   su master è avvenuto, carica `my-release` ed eseguila: tag semver + GitHub
   release in autonomia, senza chiedere.

## Regole

- Non chiedere permessi intermedi ("posso passare alla fase successiva?"):
  le fasi sono lo flujo concordato, si eseguono.
- Se una fase fallisce tecnicamente (ambiente non pronto, test rossi che non
  diventano verdi), non saltarla né nasconderla: riporta il fallimento e passa
  alla fase successiva solo se ha senso; altrimenti fermati e spiega.
- Report finale unico: stato di ogni fase, finding della review per severità,
  test manuali con output, voci di memoria aggiunte, e — se il merge è
  confermato — tag e release creati.

## Anti-pattern

- Fare merge o release senza la conferma esplicita dell'utente sul merge.
- Chiedere conferma a ogni fase.
- Saltare la retro perché "tanto era tutto ok".
