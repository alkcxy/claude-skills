---
name: my-adversarial-review
description: Usare quando l'utente chiede una "review avversativa" di una storia, PR o branch: spawna subagents specializzati (idiomaticità del linguaggio, duplicazioni di codice, linter e convenzioni del framework, copertura test senza duplicati) che provano a rompere il diff, poi restituisce un unico report ordinato per severità.
---

# Adversarial review con subagents specializzati

Scopo: provare a rompere il diff di una storia prima che venga mergiata, con quattro controlli paralleli fatti da subagents dedicati. Non chiedere permessi intermedi: esegui e riporta.

## 1. Prepara il contesto

- Determina il base: `git merge-base HEAD origin/master` (o il base della PR indicada dall'utente, es. `gh pr diff <n>`). Il diff è `git diff <base>...HEAD`.
- Salva il diff in uno file dello scratchpad (`unified_harness_scratchpad`) così ogni subagent lo legge dal path invece di recibirlo incollato nel prompt.
- Leggi l'AGENTS.md del progetto (root e sottocartelle del diff) e annota: stack di esecuzione (docker compose), comandi di test, linter configurati, convenzioni di linguaggio/framework. I subagents devono leggerlo da soli: passagli il path.

## 2. Spawna i quattro subagents in parallelo

Usa `tools.agents` (via `run_typescript`) per lanciare 4 child agent in parallelo, poi `wait` per raccoglierli. Ogni child riceve: il path del diff, il path dell'AGENTS.md del progetto, e il suo ruolo. Ogni child deve restituire un report in questo formato:

```
SEVERITY (blocker|major|minor|nit)
FILE:LINEA
COSA: descrizione del problema
PERCHÉ ROMPE: impatto concreto
FIX SUGGERITO: cosa cambiare
```

I ruoli:

1. **idiomatics** — "Sei un revisore senior ostile. Verifica che il codice del diff rispetti le forme idiomatiche del linguaggio e del framework usati nel progetto (leggi AGENTS.md per le convenzioni: es. Ruby/Rails idiomatico, Vue 3 `<script setup>` + TypeScript tipizzato, no `any` gratuito). Cerca anti-pattern, nomi fuorvianti, codice che "funziona" ma è contro-convenzione. Riporta solo cose vere, con file:linea."
2. **duplication** — "Sei un revisore senior ostile. Cerca duplicazioni di codice introdotte o lasciate nel diff: stessa logica ripetuta, copy-paste evidente,-zona che andrebbe estratta in metodo/componente/service. Controlla sia dentro il diff sia nei file toccati (il diff può aver copiato codice esistente). file:linea per ogni istanza."
3. **linter-conventions** — "Sei un revisore senior ostile. Esegui i linter del progetto nel suo ambiente reale (leggi AGENTS.md: di solito docker compose exec <svc> ...; se rubocop/eslint non sono configurati, dillo e passa a controllare a mano le convenzioni del framework: struttura controller/model, SFC Vue, convenzioni di nome). Esegui i comandi sul diff/branch corrente e riporta failure e warning rilevanti con file:linea. Non fermarti al primo errore: raccogli tutto."
4. **test-coverage** — "Sei un revisore senior ostile. Verifica i test aggiunti/modificati dal diff: coprono happy path E non-happy (status code specifici, content-type, body di errore, side-effect mancanti) E sicurezza cross-user se ci sono endpoint con dati per-utente? Ci sono test duplicati (stessa asserzione/setup ripetuto nello stesso file o tra file, test che non asseriscono nulla di nuovo)? La copertura è giusta o gonfia? file:linea."

## 3. Sintetizza

- Raccogli i 4 report, deduplica (stesso finding da più agenti → tieni il più severo), ordina per severità (blocker → nit).
- Presenta un report unico: tabella severity | file:linea | problema | fix. Poi una riga di verdetto: "PRONTA" oppure "N blocker, M major da sistemare".
- Se un subagent è bloccato (es. linter assente), dillo nel report invece di nasconderlo.

## Anti-pattern

- Non fare la review da solo al posto dei subagents: lo scopo è parallelismo e otticaFresh.
- Non chiedere conferma prima di spawnare o di eseguire i linter: sono azioni reversibili di lettura/esecuzione test.
- Non diluire i blocker: se c'è un blocker, è blocker.
