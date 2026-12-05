> **Lingua:** [English](README.md) | **Italiano**

# Thule Enterprise

Strumenti software e applicazioni multipiattaforma progettati attorno all'utilità pratica, alla trasparenza nell'elaborazione dei dati e all'autonomia dell'utente.

## Panoramica

**Thule Enterprise** sviluppa applicazioni modulari desktop e mobile (per Android, Windows e Linux) orientate alla digitalizzazione assistita, al riconoscimento ottico e all'analisi strutturata di oggetti di uso quotidiano come etichette di prodotti, confezioni e pubblicazioni.

I progetti sono concepiti affinché l'elaborazione locale deterministica e le fonti dati verificabili abbiano sempre la priorità, mentre l'intelligenza artificiale resta un livello opzionale, controllato dall'utente e mai una scatola nera opaca.

## Principi Fondamentali

- **Pipeline Trasparente e Local-First:** L'estrazione di base, la lettura dei codici a barre, la correzione ortografica e le euristiche basate su dizionari vengono eseguite localmente sul dispositivo dell'utente, mantenendo ispezionabili sia gli input grezzi sia i risultati intermedi.
- **Intelligenza Artificiale Opzionale e Disaccoppiata:** I modelli visivi e linguistici (come Google Gemini o modelli compatibili tramite OpenRouter) vengono invocati esclusivamente su esplicita richiesta dell'utente, utilizzando le sue chiavi API personali.
- **Architettura Modulare:** I motori OCR condivisi, la ricostruzione spaziale del testo e i dataset di localizzazione sono mantenuti in una libreria core riutilizzabile per garantire coerenza tra tutte le applicazioni.
- **Privacy e Sovranità dei Dati:** Zero telemetria proprietaria. Sui server di Thule Enterprise non vengono raccolti né memorizzati dati statistici sull'uso, contenuti delle scansioni o informazioni personali.
- **Sviluppo Assistito da LLM (*Vibe Coding*):** Il codice e la documentazione nascono anche attraverso flussi di sviluppo assistito da modelli linguistici, con verifica e controllo diretti dell'autore. Le questioni etiche più ampie legate all'addestramento dei modelli e all'uso degli LLM sono affrontate in altre sedi più adatte.

## Ecosistema e Repository

I repository pubblici e le relative risorse sono in fase di preparazione per il rilascio iniziale. Una volta pubblicati, ciascun progetto del profilo disporrà di un repository dedicato con documentazione specifica, istruzioni di compilazione e note di rilascio:

- **Shared core** su [GitHub](https://github.com/thule-enterprise/shared-core) e [GitLab](https://gitlab.com/thule-enterprise/shared-core) — La libreria condivisa alla base della suite (orchestrazione multi-motore OCR, ricostruzione spaziale del layout, dataset JSON per la correzione ortografica e plugin nativi di piattaforma come `windows_ocr_plugin`).
- **Thule Scan: Food** su [GitHub](https://github.com/thule-enterprise/thule-scan-food) e [GitLab](https://gitlab.com/thule-enterprise/thule-scan-food) — Applicazione multipiattaforma sviluppata in Flutter per l'analisi delle etichette alimentari e da dispensa tramite euristiche locali, interrogazione dei codici a barre su Open Food Facts e analisi opzionale con Vision Language Models.

*(Ulteriori applicazioni e moduli dedicati a domini specifici verranno aggiunti a questo elenco man mano che raggiungeranno il rilascio pubblico.)*

## Sito Web e Aggiornamenti

- **Sito Ufficiale:** [thule.it](https://www.thule.it) — Hub dei progetti, novità sui rilasci e pagine dedicate alle singole applicazioni (disponibili in inglese e in italiano).
- **Licenza:** I progetti sono distribuiti con licenze open source (come **GNU GPLv3**); fare riferimento al file `LICENSE` presente in ciascun repository per i termini specifici.
