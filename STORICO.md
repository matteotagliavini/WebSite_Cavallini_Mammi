# Storico delle versioni e rollback

Ogni versione stabile ha un'etichetta (tag) Git. Per tornare indietro si usa il nome dell'etichetta.
I comandi si eseguono nella cartella del progetto (PowerShell o Git Bash).

## Versioni

| Versione | Data       | Commit  | Contenuto |
|----------|------------|---------|-----------|
| `v4.8`   | 22/12/2026 | (tag)   | Font Nunito Sans su tutti i dispositivi (prima iPhone e Mac usavano Avenir Next) |
| `v4.7`   | 22/12/2026 | (tag)   | Prima schermata: logo, nome e qualifica ingranditi di circa un quarto, stesse proporzioni |
| `v4.6`   | 22/12/2026 | (tag)   | Prima schermata: logo e CAVALLINI nelle proporzioni del marchio, su ogni schermo |
| `v4.5`   | 22/12/2026 | (tag)   | "Scopri i servizi" e "Richiedi un appuntamento": dissolvenza e arrivo diretto, senza attraversare le sezioni intermedie |
| `v4.4`   | 22/12/2026 | (tag)   | Prima schermata: nome come nel marchio, CAVALLINI grande e spaziato, sotto "& PARTNERS" piccolo |
| `v4.3`   | 22/12/2026 | (tag)   | Marchio nel menu in alto: "Cavallini & Partners" in minuscolo e senza grassetto |
| `v4.2`   | 22/12/2026 | (tag)   | Ripristinata la sede di Bergamo (pagina sedi, "Dove siamo" in home, versione inglese) |
| `v4.1`   | 22/12/2026 | (tag)   | Pagina sedi: pulsanti "Apri in Google Maps" tutti blu |
| `v4.0`   | 22/12/2026 | (tag)   | Prima schermata chiara con logo a colori originali, marchio in maiuscolo, scorrimento graduale verso "Lo Studio", "Dove siamo" apre la pagina sedi, indirizzi di Modena e Pieve di Soligo, tolta Bergamo |
| `v3.0`   | 11/11/2026 | 21e5ae8 | Font stile Avenir, pagina sedi, team in tre categorie, prima schermata blu |
| `v2.0`   | 24/10/2026 | 4fa9a2d | Contenuti del cliente, logo ufficiale, versione inglese, servizi compatti, logo nitido |
| `v1.0`   | 14/10/2026 | 8ae2040 | Prototipo con animazione del logo e immagine di sfondo, prima dei contenuti del cliente |

Elenco completo dei commit: `git log --oneline`

## Prima di un rollback

`git status` non deve mostrare modifiche in sospeso: i comandi qui sotto le sovrascrivono.
Se ce ne sono da conservare, fai prima un commit.

## Riportare tutto il sito a una versione

Esempio con `v3.0`. Lo storico non viene cancellato: si crea un nuovo commit con i file di quella versione.

```
git restore --source=v3.0 --staged --worktree .
git restore --source=HEAD --staged --worktree STORICO.md
git commit -m "Rollback alla versione v3.0"
git push
```

Per annullare il rollback, stessi comandi con l'etichetta della versione più recente.

## Riportare un solo file

```
git restore --source=v3.0 --staged --worktree index.html
git commit -m "index.html riportato alla v3.0"
git push
```

Dopo aver ripristinato una pagina italiana, rigenera l'inglese con `python strumenti/traduci_en.py`,
oppure ripristina anche il file corrispondente in `en/`.

## Aggiungere una nuova versione

1. Aggiungi una riga in cima alla tabella qui sopra.
2. Fai il commit, poi crea l'etichetta e pubblica:

```
git tag -a v4.9 -m "Descrizione breve"
git push origin main --tags
```
