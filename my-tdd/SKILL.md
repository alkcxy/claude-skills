---
name: my-tdd
description: Usare quando si sta implementando una storia/feature e c'è da scrivere codice produttivo. Forza il ciclo red-green-refactor, la copertura dei path non-happy, i test di sicurezza per gli endpoint, e — quando i test automatici non sono possibili — la definizione di un test plan manuale strutturato prima del codice.
---

# TDD — test prima del codice, sempre

Le regole sotto nascono da bug concreti emersi solo in produzione o in review perché i test erano stati scritti dopo l'implementazione (o erano mancanti del tutto).

## Regola di base: red prima di green

- Scrivere il test, vederlo fallire, *poi* implementare.
- Se il test passa al primo colpo prima di toccare il codice produttivo, è probabilmente un test sbagliato — verificare l'assertion.
- Pattern tipico mancato: un bug di configurazione del cache (es. cache store "no-op" in test) sarebbe emerso in locale durante un test red-first, invece di emergere in produzione.

## Regole architetturali e di verifica

- **Derivati/aggregati solo dal backend (vincolo utente in memoria di progetto, non assunto):** il backend manda nel JSON i valori già calcolati; il frontend li mostra, non li ricalcola.
- **No retest per edit non funzionali:** se una modifica tocca solo commenti, whitespace o formattazione (nessuna logica, import o flusso di controllo), non rieseguire la suite: basta il diff a video.

## Worktree: sempre dentro `<root>/.worktrees/<story>`

- I worktree si creano SEMPRE dentro il progetto, in `<root>/.worktrees/<story>` (es. `crac-cloud/.worktrees/28-autolight-status`). Mai directory sibling nel workspace né in /tmp: un worktree fuori dal progetto non eredita le convenzioni del repo e si perde di vista.
- Prima di crearlo, verificare con `git status` che `.worktrees/` non compaia come untracked nel checkout principale. Se il repo non lo ignora, aggiungere `.worktrees/` a `.git/info/exclude` (modifica solo locale: nessuna modifica al repo senza branch + PR). Un worktree untracked dentro il checkout rischia di finire in un `git add -A` come copia intera del repo dentro un commit.
- Dentro il container dello stack il worktree è `<mount>/.worktrees/<story>`: il mount si legge con `docker inspect`, non si assume.

## Ambiente docker: un solo stack, mai duplicati

- Si usa sempre lo stack locale di default del progetto (quello che risponde a `docker ps`); non si creano **mai** stack compose extra (project name dedicati, porte alternative) per testare o servire un worktree. Quando l'utente dice "lo stack di test" intende quello locale.
- Il comando compose (plugin o binario) si legge dal progetto (AGENTS.md/README), non si assume.
- Il container monta la root del progetto in un path: si legge con `docker inspect <container-web> --format '{{range .Mounts}}{{if eq .Type "bind"}}{{.Destination}}{{end}}{{end}}'`, non si assume.
- Testare il worktree dentro lo stack attivo con il comando test del progetto, es.: `docker compose exec <svc> bash -c 'cd <mount>/.worktrees/<story> && <comando test del progetto>'`. Se il progetto monta `node_modules` (o equivalente) come volume condiviso, chiamare i binari da lì senza symlink.
- **Il worktree in lavorazione va SEMPRE montato sullo stack attivo, appena inizia la storia** (subito dopo la sua creazione nello step 0 di my-plan), senza aspettare che l'utente lo chieda: così la UI della storia è visibile nel browser sul container attivo per tutta la durata del lavoro, non solo ai test. Tecnica: file override con il solo bind mount del servizio app sostituito dal path assoluto del worktree (i volumi named restano), poi `up -d <svc>`; es. per un progetto con root montata in `/bilancio`:
  ```bash
  # <root>/.worktrees/wt-override.yml (non committare):
  # services:
  #   web:
  #     volumes:
  #       - /path/assoluto/.worktrees/<story>:/bilancio
  #       - node_modules:/bilancio/node_modules   # i volumi named restano identici
  docker compose -f docker-compose.yml -f .worktrees/wt-override.yml up -d web
  ```
  Verificare con `docker inspect <container-web>` che il bind mount punta al worktree. A storia finita si torna alla root con `up -d` senza override.
- **Più storie in parallelo sullo stesso progetto** (stack unico condiviso): un solo worktree può tenere il mount alla volta. Il mount va tenuto su chi **deve essere testato per primo**: la priorità la indica l'utente, altrimenti si deduce da segnali visibili (es. la PR più vicina a merge/release). Se non è indicata e non si vede alcuna priorità, si può scegliere anche a caso, ma **evitando che i lavori paralleli si contendano lo stack**: niente flip del mount a ogni giro di test — ci si alterna su finestre di tempo concordate tra le sessioni, oppure si chiede all'utente chi va per primo. Prima di ogni suite lunga verificare comunque il mount con `docker inspect <container-web>`: un'altra sessione può averlo flippato nel frattempo.

## Localizzare il codice con precisione (tool semantici)

Per trovare la funzione/endpoint sotto test, i suoi call-site e i side-effect da asserire, se il progetto ha un tool LSP-based (es. **serena**) preferire le query a livello di simbolo alla lettura di interi file:
- `find_symbol` con body per leggere esattamente la funzione da testare o rifattorizzare.
- `search_for_pattern` (grep semantico) per mappare i call-site e i punti che producono side-effect — es. dove si fa `Resource.find(params[:id])` invece di `current_user.resources.find(...)`, il bug che il test cross-user deve catturare.
- In fase di **refactor** (la R di red-green-refactor): prima di cambiare una firma, mappare tutti i riferimenti. `find_referencing_symbols` è lo strumento ideale **ma** è inaffidabile a LSP freddo (timeout o risultato vuoto) → fallback su `search_for_pattern` finché l'indice non è caldo.

Vantaggio: posizioni e firme esatte con molto meno contesto consumato rispetto a leggere interi file. La precisione delle righe evita assertions o edit basati su numeri di riga stimati.

## Coprire i path non-happy con assertions precise

I test del solo happy path lasciano passare bug strutturali. Per ogni endpoint/feature, prevedere assertions su:
- **Codici di stato** specifici: `429` per throttle, `401`/`403` per auth, `422` per validation, ecc.
- **Content-Type** della response: un `429` con `text/html` invece di `application/json` è un bug che solo un'assertion esplicita cattura.
- **Body della response** per errori: shape, campi, messaggi.
- **Side effect mancanti**: es. richiesta throttlata → nessuna scrittura su DB.

Esempio canonico: un test che simula N+1 richieste contro un endpoint con rate-limit e verifica `status 429` + `Content-Type: application/json` cattura sia eventuali bug del cache store sia il formato sbagliato della response di errore.

## Sicurezza: test esplicito per ogni endpoint

I bug di authorization (cross-user / cross-tenant access) emergono in review se non li copri con test. Per ogni endpoint con dati per-utente:

- **Test cross-user obbligatorio**: utente A autenticato tenta di leggere/modificare risorsa di utente B → deve fallire (`403` o `404`).
- Vale per: `show`, `update`, `destroy`, e qualsiasi action con `:id` di risorsa scopata all'utente.
- Pattern di bug ricorrente: una action che fa `Resource.find(params[:id])` invece di `current_user.resources.find(params[:id])` espone le risorse di tutti gli utenti — un test cross-user lo cattura subito.

Considera questo test parte della definizione di "done", non un extra.

## Quando i test automatici non sono possibili: test plan manuale

Alcune parti del codice non hanno una suite (es. UI con setup manuale, integrazioni con sistemi esterni in sandbox, browser extension senza build step). In quei casi:

- **Definire il test plan PRIMA di scrivere codice**, non dopo.
- Test plan = lista di step verificabili su ambiente reale.
- Includere il test plan nello **stesso commit** della feature, non in un commit successivo o nella PR description aggiunta dopo.
- Ogni step deve avere: precondizione, azione, risultato atteso.

Esempio di formato accettabile:
```
1. Setup: ambiente X configurato con credenziali Y.
2. Azione: chiama endpoint Z con payload W.
3. Atteso: risposta 200, body contiene campo `foo` valorizzato.
4. Atteso (side effect): record creato in tabella `bar` con `user_id = current_user.id`.
```

## Fix di solo layout CSS: il test asserisce il proxy

Quando la fix tocca solo classi CSS (es. utility flex/Bootstrap) e il DOM di test (jsdom) **non calcola il layout**, il test automatico non può verificare il risultato visivo. In quel caso:

- il test asserisce la **classe come proxy** della fix (es. `classList.contains('flex-wrap')` sulla riga coinvolta), con match esatto per token, non per sottostringa;
- il **titolo del test dice cosa asserisce davvero** (la presenza della classe), non promettendo una verifica di layout che jsdom non può fare;
- la **verifica visiva resta manuale**: va dichiarata esplicitamente nel test plan della PR come passo da eseguire su dispositivo reale, e nel report finale va detto che non è stata eseguita se non lo è stata;
- verifica che il test sia un vero regression test: senza la fix deve andare in rosso.

## Commenti: quasi sempre sono codice scritto male

La R di red-green-**refactor** include togliere i commenti rendendoli superflui.

- **Docstring sì, commenti inline no.** Se un blocco ha bisogno di un commento
  per spiegarsi, estrarre un metodo con un nome che dica quello che direbbe il
  commento, o una costante autodescrittiva. Il nome resta corretto anche quando
  il codice cambia; il commento no.
- **Una docstring dice cosa fa il codice adesso, non come era prima.** Niente
  "ogni getter riparsava il file", niente "prima erano tre variabili globali",
  niente misure del miglioramento: il racconto del difetto e di come è stato
  risolto sta nel commit e nella PR, dove resta datato. Nel codice invecchia, e
  chi legge deve attraversare la storia per arrivare all'unica riga che gli
  serve. Vale anche per le docstring delle classi di test e per gli header dei
  file di configurazione.
- **Inglese** per tutto ciò che resta nel codice: docstring, nomi, messaggi.
- **Mai riferimenti a numeri di issue** (`#44`, `#22`) nel codice: invecchiano
  male e legano il sorgente a una storia finita. Le motivazioni legate a una
  storia vanno nel messaggio di commit o nella descrizione della PR, che sono
  il posto giusto per il contesto temporaneo.
- **File di configurazione**: `config.ini` e simili sono l'unico posto dove i
  commenti *servono* davvero — li legge un operatore, non uno sviluppatore, e
  spiegano cablaggi e soglie che il nome della chiave non dice. Anche lì però
  l'inglese, come nel resto.
- **Codice commentato** (righe di codice disattivate con `#`): si cancella. Se
  serviva, è nella storia git.

Prima di lasciare un commento, chiedersi: *un nome migliore lo elimina?* Se sì,
il commento è il sintomo, non la cura.

## Output dell'implementazione TDD

Prima di considerare l'implementazione "done":
1. **Test rossi visti** prima di scrivere il codice produttivo (red-green-refactor reale).
2. **Path non-happy coperti** con assertions precise (status, content-type, body).
3. **Test cross-user** per ogni endpoint scopato all'utente.
4. **Test plan manuale** scritto nello stesso commit, se la suite automatica non copre.
5. **Push del branch e creazione della PR** — dopo che i test automatici passano, fare push e aprire la PR.
6. **Test plan eseguito** almeno una volta sull'ambiente reale, **dopo la creazione della PR** (vedi skill `my-review`).

## Creare la PR

La PR è parte del "done", non un extra opzionale: senza PR aperta il lavoro non è reviewabile né mergiabile, e la storia resta appesa. Dopo che i test automatici passano, push del branch e apertura della PR (sempre, non "dopo"):

```bash
git push -u origin <branch>
gh pr create --title "<titolo>" --body "$(cat <<'EOF'
## Summary
- <bullet point delle modifiche>

## Test plan manuale
<copiare qui il test plan manuale se presente, altrimenti "N/A — copertura automatica completa">

🤖 Generated with [Claude Code](https://claude.com/claude-code)
EOF
)"
```

- Il titolo segue il formato dei commit recenti del repo.
- Il test plan manuale va nel body della PR, non in un commit separato dopo.
- I test manuali si eseguono **dopo** aver aperto la PR, non prima.

## Anti-pattern da evitare

- Scrivere il codice e poi i test "per coprire".
- Test che asseriscono solo `expect(response).to be_successful` senza controllare status code e content-type.
- Endpoint API senza un test esplicito di authorization cross-user.
- Spiegare con un commento quello che un nome di metodo o costante direbbe meglio.
- Aprire una docstring raccontando com'era il codice prima della modifica, o di quanto è migliorato.
- Citare numeri di issue nel codice invece che nel commit o nella PR.
- Lasciare righe di codice commentate "per sicurezza": c'è git.
- "Aggiungerò il test plan dopo nella PR description".
- Saltare il test plan manuale perché "tanto la feature funziona, l'ho provata al volo".
- Eseguire i test manuali prima di aprire la PR.
- Fermarsi ai test verdi senza push e PR: la storia non è chiusa finché la PR non esiste.
- Rieseguire la suite completa dopo edit di soli commenti o formattazione: non può cambiare comportamento, il diff basta.
- Rinominare o spostare un simbolo senza prima mappare tutti i suoi riferimenti (a LSP caldo via `find_referencing_symbols`, altrimenti via `search_for_pattern`).
