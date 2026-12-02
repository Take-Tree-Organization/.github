# Politica di sicurezza — Take Tree Organization

## Versioni supportate

La sicurezza viene applicata al branch principale (`main`) di ogni repository attivo e alle release recenti dei progetti che ne pubblicano.

| Stato | Supporto |
| --- | --- |
| 🟢 Attivo | Supportato |
| 🟡 Deprecato | Solo correzioni critiche |
| 🔴 Non supportato | Nessun aggiornamento |

## Segnalare una vulnerabilità

**Non aprire una issue pubblica.** Le informazioni su una vulnerabilità non ancora corretta devono rimanere riservate.

Segnala privatamente:

- tramite il pulsante **Report a vulnerability** nella scheda *Security* del repository, se abilitato;
- oppure contattando direttamente un owner dell'organizzazione via GitHub o Discord.

Includi:

- descrizione della vulnerabilità e del suo impatto;
- passaggi o proof-of-concept (minimo necessario);
- componenti e versioni coinvolte;
- eventuali suggerimenti di mitigazione.

## Tempi di risposta

| Fase | Tempo indicativo |
| --- | --- |
| Conferma della ricezione | entro 3 giorni lavorativi |
| Valutazione iniziale | entro 7 giorni lavorativi |
| Rilascio della correzione | in base alla gravità e alla complessità |

## Divulgazione

Chiediamo ai segnalanti di mantenere la riservatezza fino alla correzione. Una volta risolto, l'owner del progetto deciderà la divulgazione pubblica, accreditando il segnalante se lo desidera.

## Hardening dell'organizzazione

Le nuove repository nascono con:

- Dependabot alerts e security updates
- Dependency graph
- Secret scanning con push protection
- Firma dei commit web obbligatoria (`web_commit_signoff_required`)
- Permesso di base per i membri: **sola lettura**
- Fork dei repository privati disabilitati

## Regole per i contributori

- Non committare mai token, password, chiavi API o credenziali.
- Non includere asset di gioco, dump, chiavi di cifratura o materiale soggetto a copyright.
- Usa percorsi fuori dal repository per dati locali e configurazioni.
- Se un segreto viene committato per errore, ruotalo immediatamente e segnala la situazione a un owner.

---

🌱 **Take Tree Organization** — *grown together, built in the open.*
