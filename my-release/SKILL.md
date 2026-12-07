---
name: my-release
description: Usare quando si fa una release dopo merge sul default branch: bump semver, changelog nel body della release del repo, tag annotato e push del tag. Se il merge è già avvenuto si procede in autonomia; si rimanda solo se l'utente lo chiede esplicitamente. La convenzione di release (formato tag, note, cosa triggera il CI) si legge dal progetto, non si assume.
---

# Release — tag + changelog nelle note di release

**Non assumere linguaggi, strumenti o convenzioni**: la convenzione di release
va letta dal progetto stesso ogni volta:

- tag esistenti: `git tag --sort=-creatordate` (formato, es. semver `vX.Y.Z`)
- release esistenti: `gh release list`, poi `gh release view <ultima> --json name,body` per il formato del titolo e del changelog
- cosa triggera una release: i workflow in `.github/workflows/*.yml` (es. build/publish di immagini su push di tag)
- se il progetto non ha release/tag, lo si chiede all'utente prima di inventare una convenzione

## Procedura

1. Sincronizza il default branch: `git checkout master && git pull --ff-only origin master` (o `main`, come da progetto).
2. Ultimo tag: `git tag --sort=-creatordate | head -1`. Il prossimo bump si deriva dai commit/PR mergiati da quel tag (`git log <ultimo-tag>..origin/master --oneline`); se il bump non è ovvio (fix/feat/breaking), lo decide l'utente.
3. Changelog: un punto per PR/commit mergiato dall'ultimo tag, raggruppato per area e nello stile delle release precedenti del progetto; se le release precedenti hanno una riga di test finale, riportala con i numeri dell'ultima suite completa del progetto.
4. Tag annotato sul commit del default branch, nel formato dei tag esistenti: `git tag -a <tag> -m "<messaggio>"`.
5. **Pubblicazione:** se il merge sul default branch è già avvenuto, si procede **in autonomia** con push del tag e creazione della release. Si rimanda solo se l'utente dice esplicitamente di rimandare la versione a un prossimo merge.
   - push del tag: `git push origin <tag>`
   - creazione release: `gh release create <tag> --title "<titolo>" --notes-file <file-changelog.md>` (adatta il formato a quello delle release esistenti)
6. Verifica: la release appare (`gh release view <tag>`); il workflow del progetto partito sul tag/committer (`gh run list --limit 3`); l'eventuale artifact pubblicato (es. immagine) è in build.

## Anti-pattern da evitare

- Assumere che il progetto usi semver, tag `v*`, GitHub release o un certo CI: leggerli dai tag/release/workflow esistenti.
- Tag leggeri (non annotati) o push di branch al posto del tag, se la convenzione usa tag annotati.
- Release senza tag o tag senza release, se la convenzione le vuole entrambe.
- Push del tag o creazione release senza che il merge sia avvenuto, oppure dopo che l'utente ha chiesto di rimandare la versione.
- Aggiungere un file CHANGELOG al repo se il progetto non lo usa.
