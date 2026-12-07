---
name: my-retro
description: Usare quando l'utente corregge un comportamento dell'agente o dà una regola nuova, e per fare retrospettiva sulle correzioni accumulate: registrarle subito in memoria persistente (un file per fatto, indicizzato in MEMORY.md) e convertirle in miglioramenti delle skill esistenti tramite branch + PR su questo repo.
---

# Retro — catturare le correzioni e migliorare le skill

Le correzioni dell'utente valgono più di qualsiasi altra regola: se restano
solo in chat, il contesto si resetta e l'errore si ripete.

## Registrare una correzione (subito, nella stessa sessione)

1. Nella directory di memoria del progetto corrente
   `~/.claude/projects/<slug>/memory/` (slug = path assoluto del progetto con
   ogni carattere non alfanumerico sostituito da `-`):
   - un file per fatto, con frontmatter `name` / `description` / `metadata.type`
     (`user` per regole decise dall'utente, `feedback` per correzioni al
     comportamento dell'agente, `project` per fatti del repo, `reference` per
     riferimenti esterni);
   - dentro il file: il fatto, perché vale, come applicarlo;
   - aggiorna un file esistente invece di duplicarlo; cancella le memorie che
     si rivelano sbagliate;
   - aggiungi una riga indice in `MEMORY.md`: `- [Titolo](file.md) — gancio`;
   - non salvare ciò che il repo già dice (codice, git, AGENTS.md).
2. Conferma all'utente in una riga che la correzione è registrata e dove.

## Retrospettiva (su richiesta dell'utente, o a fine lavoro substantial)

1. Leggi `MEMORY.md` e tutti i file di memoria del progetto (degli altri
   progetti solo se l'utente lo chiede esplicitamente).
2. Estrai solo le voci `type: user` e `type: feedback` non ancora riflesse in
   una skill.
3. Per ogni correzione, mappa la skill a cui appartiene (`my-plan`, `my-tdd`,
   `my-review`, ...) oppure proponi una skill nuova.
4. Produci un piano concreto: file SKILL.md, sezione, testo proposto (in
   italiano, come le skill esistenti).
5. Se l'utente approva, applica le modifiche su un branch dedicato da `main`
   di questo repo, un commit per skill, poi push e PR con descrizione in
   ASD-STE100 Simplified Technical English (max 2 paragrafi, 250 parole).

## Anti-pattern da evitare

- Lasciare una correzione solo nella conversazione.
- Duplicare una memoria esistente invece di aggiornarla.
- Salvare in memoria ciò che codice o AGENTS.md già dicono.
- Modificare le skill senza branch + PR su questo repo.
- Merge o push su `main` in autonomia.
