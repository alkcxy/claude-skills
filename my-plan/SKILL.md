---
name: my-plan
description: Usare quando si inizia a lavorare su una storia/issue/feature e serve fare planning prima di scrivere codice. Forza la lettura dell'issue, la verifica dell'ambiente di esecuzione, il controllo della config del framework e l'identificazione dei prerequisiti tecnici.
---

# Plan — preparare il terreno prima di scrivere codice

Le regole sotto evitano i fallimenti più tipici della fase di planning: assunzioni sull'ADR, comandi lanciati sull'ambiente sbagliato, dipendenze aggiunte senza verificare la config su cui poggiano, prerequisiti scoperti a metà implementazione.

## Checklist da eseguire prima di toccare codice

### 0. Creare il branch della storia (PRIMO PASSO, sempre)

- Tornare su master/main ed aggiornarlo da origin **prima** di creare il branch:
  ```bash
  git checkout master
  git pull origin master
  git checkout -b feature/<nome-storia>
  ```
- Non creare il branch da un branch di una storia precedente, anche se ci si trova già lì: il punto di partenza deve essere sempre master/main sincronizzato con origin.
- Questo va fatto **prima** di leggere l'issue, prima di toccare qualsiasi file.
- **Anti-pattern critico:** non eseguire prima l'investigazione sul codice e poi lo step 0 alla fine. Il codice da investigare deve essere quello del branch aggiornato, non quello di un branch precedente. Step 0 prima, investigazione dopo.
- **Se il progetto usa worktree per storia** (lo dice AGENTS.md/README, es. `.worktrees/<story>/`): creare subito il worktree del branch e **montarlo subito sullo stack docker attivo** (override del solo bind mount del servizio app, poi `up -d` del servizio — dettagli in my-tdd), senza aspettare che l'utente lo chieda: così la UI della storia è visibile nel browser durante tutto il lavoro. A storia finita si torna alla root con `up -d` senza override.

### 1. Leggere l'issue, non solo l'ADR

- Aprire l'issue collegata alla storia come primo passo, sempre.
- L'ADR descrive la decisione; l'issue spesso contiene: formato esatto delle response, casi limite, dipendenze precise, vincoli di sicurezza.
- Non assumere che l'ADR sia esaustivo. Se manca un dettaglio nell'issue, chiarirlo con l'utente prima di proporre un'implementazione.

### 2. Verificare l'ambiente di esecuzione

- Molti progetti supportano più modalità (es. container vs runtime nativo, opzioni A/B nel README). Verificare quale è disponibile *prima* di eseguire qualsiasi comando.
- Comandi tipici di verifica: `which <toolchain>`, `docker ps`, lettura della sezione setup del README.
- Evita tentativi a vuoto: un controllo costa secondi, un comando lanciato sull'ambiente sbagliato può sporcare lo stato del progetto.
- **Docker: un solo stack locale, mai duplicati.** Non creare mai stack compose aggiuntivi (project name dedicati, porte alternative): si usa sempre lo stack locale di default del progetto (quello che risponde a `docker ps`). Quando l'utente dice "lo stack di test" intende quello locale. Il comando compose e la struttura dei worktree si leggono dal progetto (AGENTS.md/README), non si assumono. Il worktree in lavorazione va sempre montato sullo stack attivo (regola in `my-tdd`); i comandi per testare dentro quello stack sono in `my-tdd`.

### 3. Controllare la config del framework prima di aggiungere dipendenze

- Librerie/middleware spesso dipendono da configurazioni preesistenti (es. un cache store reale e non un no-op, un middleware già montato, una struttura di routing).
- Eseguire un controllo preventivo della config prima di aggiungere la dipendenza: scoprire un componente "no-op" o assente *prima* evita bug che altrimenti emergono solo in produzione.
- Esempio di pattern: leggere la config attiva del cache/queue/auth via runner del framework, ispezionare la lista middleware, controllare initializer rilevanti.

### 4. Anticipare i prerequisiti tecnici

Prima di dichiarare il planning completo, elencare esplicitamente:
- Configurazioni esterne richieste (es. ID di un'estensione, secret, env var, chiavi API).
- Codice esistente da riutilizzare invece di duplicare. Per cercarlo, se il progetto ha un tool semantico LSP-based (es. **serena**), preferire la ricerca a livello di simbolo (`search_for_pattern`, `find_symbol` con body) a `grep` o alla lettura di interi file: restituisce firma e posizione esatte e costa molto meno contesto (~60-80% di token in meno a parità di fatti verificati). Caveat: a LSP "freddo" `find_referencing_symbols` e il primo `find_symbol` possono andare in timeout o tornare vuoti → finché l'indice non è caldo, affidarsi a `search_for_pattern` (grep semantico). Usare invece agenti di esplorazione ampi per la discovery iniziale non delimitata, dove il cold-start del LSP penalizza di più.
- Vincoli del runtime (es. ambienti senza stato in-memory persistente, sandbox con permessi limitati).
- Vincoli architetturali decisi dall'utente e salvati nella memoria di progetto (non assunti: per il progetto corrente, es., aggregati e riepiloghi si calcolano solo nel backend e arrivano al frontend già pronti nel JSON — mai ricalcolarli lato client).
- Modalità di test disponibili: c'è una suite automatizzata? Se no, va previsto un test plan manuale (vedi skill `my-tdd`).

## Output del planning

Prima di passare all'implementazione, comunicare in forma sintetica:
1. **Cosa dice l'issue** che non è nell'ADR (o conferma che l'ADR copre tutto).
2. **Ambiente scelto** e perché.
3. **Verifiche di config eseguite** e risultato.
4. **Prerequisiti** identificati con piano per ciascuno (placeholder, riuso, vincoli).
5. **Strategia di test** (automatica o manuale strutturata).

Se uno di questi punti è incerto, fermarsi e chiarire prima di scrivere codice.

### Salvare il piano su file (senza committare)

Dopo aver comunicato il piano, salvarlo in `docs/piano-<nome-storia>.md` nel progetto **senza fare commit**. Questo permette all'utente di resettare il contesto di Claude e avviare l'implementazione in una sessione fresca, con il piano già disponibile come file di riferimento.

## Anti-pattern da evitare

- Iniziare a lavorare senza aver fatto `git pull` e creato il branch dedicato.
- Iniziare a scrivere codice basandosi solo sull'ADR.
- Lanciare comandi del framework senza aver verificato che la toolchain sia disponibile sull'ambiente corrente.
- Aggiungere una dipendenza senza aver controllato la config su cui poggia.
- Duplicare logica già presente perché non si è cercato nel codice esistente.
- Leggere interi file (o lanciare agenti di esplorazione ampi) per verificare posizione o firma di un simbolo quando è disponibile un tool semantico che risponde con una query mirata.
- Rimandare la definizione del test plan a "dopo".
- Lasciare il piano solo nella conversazione senza salvarlo su file: il contesto può essere resettato prima dell'implementazione.
