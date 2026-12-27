---
name: my-review
description: Usare prima di considerare una storia/PR "done", quando si riepiloga lo stato al utente, quando si descrivono gli endpoint/funzionalità disponibili, e per la review avversativa con subagents specializzati (idiomaticità, duplicazioni, linter/convenzioni, copertura test, commenti). Forza la verifica manuale, l'allineamento tra descrizione e codice reale del branch, la documentazione dei workaround temporanei e un tono non paternalistico.
---

# Review — chiudere una storia senza tradire la realtà

Le regole sotto nascono da disallineamenti tra descrizione e realtà, e da output paternalistici che hanno irritato l'utente in passato.

## Regola di base: descrivere il branch, non il default

Quando si comunica all'utente cosa è disponibile (endpoint, comandi, funzionalità):
- Riferirsi al **codice della storia in lavorazione**, non al branch di default (`main`/`master`).
- L'utente può aver deployato un feature branch senza mergiarlo: lo stato del deploy non si deduce dallo stato della PR.
- Se non sei certo di quale ref l'utente sta guardando, chiedi (`git branch --show-current`, `git log -1 --oneline`).

## Cause radice: verificare l'inferenza portante

- Prima di presentare una causa radice, nominare l'inferenza su cui poggia e chiedersi se è stata verificata o assunta. Se non è verificabile, dirlo esplicitamente invece di esporla come fatto.
- Le misure raccolte e accantonate come "secondarie" meritano un secondo sguardo quando la teoria principale ha bisogno di un'assunzione non verificata per stare in piedi: spesso puntano già alla causa vera.

## Test manuale come parte di "done"

I test automatici passanti **non** sono sufficienti per chiudere una storia.

**Per storie API / backend:**
- Avviare il server locale nell'ambiente verificato in fase di plan.
- Eseguire almeno le richieste rappresentative degli endpoint toccati dalla storia (es. `curl`, `httpie`).
- Verificare: status code, content-type, body, side-effect su DB.
- Riportare il comando eseguito e l'output osservato all'utente prima di dichiarare "done".

**Per storie con UI o componenti senza suite automatica:**
- Avviare l'ambiente reale di esecuzione.
- Eseguire il test plan manuale definito in fase TDD.
- Riportare quali step hanno passato e quali no.

Se il test manuale non è stato eseguito, dirlo esplicitamente invece di affermare che la feature funziona.

## Documentare i workaround temporanei

Se durante l'implementazione si è usato un placeholder o un workaround che andrà aggiornato:
- **Scriverlo nella PR description**, non solo nei commenti del codice o nella chat.
- Specificare: cos'è il placeholder, perché è temporaneo, **come e quando** sostituirlo.

Formato consigliato:
> Workaround: il valore X in `path/to/file.ext` è un placeholder. Va sostituito con il valore definitivo Y ottenuto da Z, prima del rilascio in produzione.

## Non essere paternalistici

L'utente ha già preso decisioni: rispettarle.

**Da evitare:**
- Avvertimenti su scelte che l'utente ha già fatto consapevolmente (es. token in plain text in un contesto di sviluppo).
- Richiedere conferma per operazioni già autorizzate ("sicuro di voler procedere con X?").
- Aggiungere disclaimer/cautele non richieste a fine risposta.
- Riepiloghi del tipo "ricorda che in produzione dovresti..." quando l'utente sta lavorando in sviluppo e lo sa.

**Da fare:**
- Se hai un dubbio fondato basato su evidenza concreta nel codice, sollevarlo *una volta*, in modo specifico, e procedere.
- Se l'utente conferma "lo so", non riproporlo.
- Output asciutti: cosa è stato fatto, cosa serve verificare. Niente padding.

## Output di chiusura storia

Quando si riporta all'utente la chiusura di una storia, includere:
1. **Branch e ref** su cui si è lavorato (`git log -1 --oneline`).
2. **Test automatici eseguiti** e risultato.
3. **Test manuale eseguito**: comandi/step e output osservato.
4. **Workaround temporanei** presenti e dove sono documentati.
5. **Endpoint/funzionalità disponibili** descritti in base al codice del branch.

Nessuna delle voci sopra va omessa per brevità. Se una non si applica, scrivere esplicitamente "n/a perché ..." invece di saltarla.

## Release dopo il merge

Se la storia è mergiata su `master`/`main` e serve una release, usa la skill `my-release`: tag semver annotato + GitHub release con changelog nel body. Se il merge è già avvenuto si procede in autonomia; si rimanda solo se l'utente chiede esplicitamente di rimandare la versione a un prossimo merge.

## Anti-pattern da evitare

- "I test passano, è pronto" senza aver eseguito un test manuale.
- Descrivere endpoint guardando il branch di default quando l'utente è su un feature branch.
- Workaround lasciati solo come `# TODO` nel codice senza essere ripresi nella PR description.
- Trailing summary con avvertimenti non richiesti.
- Chiedere conferma per azioni già esplicitamente autorizzate dall'utente.

# Review avversativa con subagents specializzati

Quando l'utente chiede una "review avversativa" di una storia, PR o branch,
prova a rompere il diff con cinque controlli paralleli fatti da subagents
dedicati. Non chiedere permessi intermedi: esegui e riporta.

## 1. Prepara il contesto

- Base: `git merge-base HEAD origin/master` (o il base della PR indicata). Diff: `git diff <base>...HEAD`.
- Salva il diff in uno file dello scratchpad, così ogni subagent lo legge dal path.
- Leggi l'AGENTS.md del progetto e passa il path ai subagents: le convenzioni si leggono dal progetto, mai hardcoded.

## 2. Spawna i cinque subagents in parallelo

Usa `tools.agents` (via `run_typescript`) per lanciare 5 child agent in parallelo, poi `wait` per raccoglierli. Ogni child riceve: path del diff, path dell'AGENTS.md, il suo ruolo, e deve restituire un report in questo formato:

```
SEVERITY (blocker|major|minor|nit)
FILE:LINEA
COSA: descrizione del problema
PERCHÉ ROMPE: impatto concreto
FIX SUGGERITO: cosa cambiare
```

I ruoli:

1. **idiomatics** — verifica che il diff rispetti le forme idiomatiche del linguaggio e del framework del progetto (Ruby/Rails idiomatico, Vue 3 `<script setup>` + TS tipizzato, no `any` gratuito). Solo cose vere, con file:linea.
2. **duplication** — cerca duplicazioni introdotte o lasciate nel diff: logica ripetuta, copy-paste, codice che andrebbe estratto in metodo/componente/service. file:linea per ogni istanza.
3. **linter-conventions** — esegui i linter del progetto nel suo ambiente reale (leggi AGENTS.md: di solito docker compose exec) e controlla le convenzioni del framework. Raccogli tutti i failure, non fermarti al primo.
4. **test-coverage** — i test del diff coprono happy path E non-happy (status code, content-type, body di errore, side-effect) E cross-user sugli endpoint con dati per-utente? Ci sono test duplicati o che non asseriscono nulla di nuovo?
5. **comments** — controlla i SOLI commenti introdotti dal diff, non quelli preesistenti non toccati. Estraili con `git diff <base>...HEAD | grep '^+' | grep '#'` (e l'equivalente con `//` per i sorgenti frontend) e giustifica ognuno. Segnala come finding quando: il blocco supera 3 righe (la preferenza è 1-2: il limite è un tetto, non un obiettivo); il commento racconta come era il codice prima o perché è stata fatta una scelta (la storia sta nel commit e nella PR, non nel codice); ripete quello che il nome del metodo, della costante o del test dice già; è un commento inline in un test che narra i passi invece di asserire; usa metafore in nomi di test o messaggi di asserzione; riferimenti a issue nel codice. La lingua dei commenti si legge dalle convenzioni del progetto (AGENTS.md), non si assume.

## 3. Sintetizza

- Deduplica i 5 report (stesso finding da più agenti → tieni il più severo), ordina per severità.
- Report unico: tabella severity | file:linea | problema | fix, poi verdetto: "PRONTA" oppure "N blocker, M major".
- Se un subagent è bloccato (es. linter assente), dillo nel report.

## 4. Finding fuori ambito: follow-up o inclusione su richiesta

I finding emersi dalla review che non appartengono all'argomento della storia corrente (es. duplicazioni pre-esistenti in file vicini) si propongono **di default come issue di follow-up separate**, senza toccarli nella PR corrente.

Se l'utente chiede **esplicitamente** di includerli nella PR corrente (es. "fallo in questa PR"), esegui senza riproporre la regola "una issue, un argomento": la deroga esplicita dell'utente vince sulla regola standing. In quel caso:

- fai un commit separato per il lavoro aggiuntivo, sulla stessa PR;
- aggiorna il body della PR perché descriva anche il lavoro aggiunto (descrizione allineata al codice del branch);
- registra la deroga in memoria persistente (`metadata.type: feedback`), perché è una preferenza dell'utente che vale anche nelle prossime sessioni.
