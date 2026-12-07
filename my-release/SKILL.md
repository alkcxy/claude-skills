---
name: my-release
description: Usare quando si fa una release dopo merge su master/main: bump semver, changelog nel body della GitHub release e tag annotato vX.Y.Z. Se il merge è già avvenuto si procede in autonomia con push del tag e release; si rimanda solo se l'utente lo chiede esplicitamente.
---

# Release — tag semver + GitHub release con changelog

Convenzione verificata su alkcxy/BilancioFamiliare:

- tag **annotato** `vX.Y.Z` sul commit di `master` (semver: fix → patch, feature → minor, breaking → major)
- GitHub release con `name` = `vX.Y.Z — <titolo breve in inglese>` e `body` = changelog **in italiano**, raggruppato per aree (`## Frontend`, `## API`, `## Security`, ...), con riga finale `Test: Rails N run 0 failure, vitest M pass, build ok.`
- il push del tag `v*` fa partire il workflow `docker-build.yml`, che pusha l'immagine Docker Hub con quel tag
- niente `CHANGELOG.md` nel repo: il changelog vive solo nel body della release GitHub

## Procedura

1. Sincronizza il default branch: `git checkout master && git pull --ff-only origin master`.
2. Ultimo tag: `git tag --sort=-creatordate | head -1`. Il prossimo bump semver si deriva dai commit/PR mergiati da quel tag (`git log <ultimo-tag>..origin/master --oneline`); se non è ovvio, lo decide l'utente.
3. Changelog: un punto per PR/commit mergiato, raggruppato per area, in italiano; riga finale `Test:` con i numeri dell'ultima suite completa eseguita.
4. Tag annotato in locale: `git tag -a vX.Y.Z -m "vX.Y.Z — <titolo>"`.
5. **Pubblicazione:** se il merge su `master` è già avvenuto, si procede **in autonomia** con push del tag e creazione della release. Si rimanda solo se l'utente dice esplicitamente di rimandare la versione a un prossimo merge.
   - push del tag: `git push origin vX.Y.Z`
   - creazione release: `gh release create vX.Y.Z --title "vX.Y.Z — <titolo>" --notes-file <file-changelog.md>`
6. Verifica dopo il ok: `gh release view vX.Y.Z` mostra la release; `gh run list --workflow docker-build.yml --limit 3` mostra il run partito sul tag; l'immagine con tag `vX.Y.Z` finisce su Docker Hub a build completata.

## Anti-pattern da evitare

- Tag leggeri (non annotati) o push di branch al posto del tag.
- Release senza tag o tag senza release: restano disallineati.
- Push del tag o creazione release senza che il merge sia avvenuto, oppure dopo che l'utente ha chiesto di rimandare la versione a un prossimo merge.
- Aggiungere un `CHANGELOG.md` al repo se il progetto non lo usa.
- Dimenticare la riga `Test:` nel body della release.
