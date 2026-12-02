# Linee guida per i contributi — Take Tree Organization

Grazie per voler contribuire! Queste linee guida si applicano a tutti i repository pubblici dell'organizzazione. Per i repository privati valgono regole aggiuntive definite nel progetto.

## Prima di iniziare

1. Verifica che non esista già una issue o una pull request sullo stesso tema.
2. Per modifiche importanti, apri prima una issue per discuterne con la community.
3. Leggi il [codice di condotta](CODE_OF_CONDUCT.md).

## Segnalare un problema

Usa il template **Bug report** e includi:

- descrizione chiara del problema;
- passaggi per riprodurlo;
- comportamento atteso vs. osservato;
- versione, sistema operativo e contesto rilevante;
- log o screenshot, se utili (senza dati personali o segreti).

## Proporre una funzionalità

Usa il template **Feature request** e descrivi:

- il problema che la funzionalità risolve;
- la soluzione proposta;
- le alternative valutate;
- eventuali impatti su API, documentazione o sicurezza.

## Flusso di lavoro

```bash
# 1. Fork del repository (per i progetti pubblici)
git clone https://github.com/<tuo-account>/<repository>.git
cd <repository>

# 2. Crea un branch dedicato
git checkout -b feature/nome-breve

# 3. Applica le modifiche e verifica
#    (usare i comandi di test definiti nel progetto)

# 4. Commit con messaggio chiaro
git commit -m "feat: aggiungi supporto per X"

# 5. Push e apri la pull request
git push -u origin feature/nome-breve
```

## Convenzioni sui commit

Formato consigliato: `tipo: descrizione breve`

| Tipo | Uso |
| --- | --- |
| `feat` | Nuova funzionalità |
| `fix` | Correzione di un bug |
| `docs` | Documentazione |
| `refactor` | Rifattorizzazione senza cambi di comportamento |
| `test` | Aggiunta o modifica di test |
| `chore` | Manutenzione, build, dipendenze |

La descrizione deve essere in italiano o in inglese, concisa e al presente.

## Pull request

- Usa il template condiviso e compila tutte le sezioni rilevanti.
- Collega la issue correlata (`Closes #123`).
- Mantieni la PR focalizzata su un singolo argomento.
- Aggiungi test per le modifiche funzionali.
- Aggiorna la documentazione quando necessario.
- Attendi la review prima di fare merge.

## Standard di qualità

- Il codice deve rispettare formatter e linter del progetto.
- Nessun segreto, credenziale, token o dato personale nei file.
- Nessun asset, binario proprietario o contenuto coperto da copyright.
- Le nuove dipendenze vanno giustificate nella descrizione della PR.

## Sicurezza

Per vulnerabilità, segui [`SECURITY.md`](SECURITY.md). **Non** pubblicare dettagli di sicurezza in issue o discussioni pubbliche.

---

🌱 **Take Tree Organization** — *grown together, built in the open.*
