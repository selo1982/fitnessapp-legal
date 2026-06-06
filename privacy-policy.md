# Informativa sulla privacy — FitnessApp

**Ultimo aggiornamento:** 26 maggio 2026  
**App:** FitnessApp  
**Package Android:** `com.selogni.fitnessapp`  
**Sviluppatore:** selo1982 (uso personale)

---

## 1. Introduzione

La presente informativa descrive come **FitnessApp** tratta i dati personali e i dati relativi alla salute e all’attività fisica dell’utente.

FitnessApp è un’applicazione Android sviluppata per **uso personale**: consente di visualizzare statistiche di fitness sincronizzando i dati da **Huawei Health** (tramite HMS Health Kit) e, ove disponibile, da **Health Connect**, verso un database privato gestito dall’utente.

L’app **non vende**, **non affitta** e **non condivide** i dati con terze parti per finalità commerciali o pubblicitarie.

---

## 2. Titolare del trattamento

Il titolare del trattamento è lo **sviluppatore e utilizzatore** dell’applicazione (account personale).

**Contatti per richieste sulla privacy:**
- Repository GitHub: [https://github.com/selo1982/FitnessApp](https://github.com/selo1982/FitnessApp)
- Issue / segnalazioni: [https://github.com/selo1982/FitnessApp/issues](https://github.com/selo1982/FitnessApp/issues)

---

## 3. Dati raccolti

In base alle autorizzazioni concesse dall’utente, l’app può leggere e memorizzare i seguenti tipi di dati:

### 3.1 Dati di attività fisica
- Numero di passi (giornalieri e intraday)
- Distanza percorsa
- Calorie bruciate
- Intensità dell’attività (media/alta)
- Riepilogo attività giornaliero
- Registri e sessioni di workout (tipo sport, durata, orari)

### 3.2 Dati tecnici e di sync
- Identificativi di sessione OAuth Huawei (token gestiti dal sistema)
- Data e ora dell’ultima sincronizzazione
- Metadati tecnici necessari al funzionamento dell’app (es. versione app, stato connessione al server)

L’app **non** utilizza i dati per diagnosi, cura o prevenzione di malattie.

---

## 4. Fonti dei dati

I dati provengono esclusivamente da:

1. **Huawei Health / HMS Health Kit** — dopo login Huawei ID e autorizzazione esplicita dell’utente
2. **Health Connect** (Android) — se l’utente concede i permessi corrispondenti
3. **Inserimento manuale** — solo se l’utente inserisce dati direttamente nell’app

L’utente può revocare l’accesso in qualsiasi momento dalle impostazioni di **Huawei Health** (Privacy → HUAWEI Health Kit) e dalle impostazioni di sistema Android.

---

## 5. Finalità del trattamento

I dati sono trattati **solo** per:

- Visualizzare dashboard, riepiloghi giornalieri e settimanali
- Sincronizzare automaticamente i dati fitness al posto dell’inserimento manuale
- Conservare uno storico personale su server/database privato dell’utente
- Calcolare statistiche e grafici di attività e benessere

**Non** sono effettuate profilazione commerciale, marketing o cessione a terzi.

---

## 6. Base giuridica (GDPR)

Per utenti nell’Unione Europea, le basi giuridiche principali sono:

- **Consenso** dell’utente (autorizzazione Huawei Health Kit / Health Connect)
- **Interesse legittimo** del titolare per l’uso personale dell’applicazione e la gestione dei propri dati fitness

---

## 7. Dove sono conservati i dati

I dati sincronizzati vengono inviati a un **server backend privato** sulla rete locale (LAN) dell’utente e memorizzati in un database **MySQL** (`fitness_db`).

Caratteristiche:
- Server gestito personalmente dallo sviluppatore/utente
- Accesso limitato alla rete domestica (e, ove configurato, accesso remoto personale via VPN)
- Nessun hosting cloud pubblico di terze parti per i dati sanitari/fitness

I token di autenticazione Huawei possono essere conservati sul dispositivo e sul backend privato esclusivamente per mantenere attiva la sincronizzazione autorizzata dall’utente.

---

## 8. Condivisione con terze parti

FitnessApp **non condivide** dati personali o dati sanitari con:

- Inserzionisti
- Broker di dati
- Piattaforme di analytics di terze parti

I dati transitano solo tra:
- Dispositivo Android dell’utente
- App Huawei Health / HMS Core (come fonte autorizzata)
- Server backend privato dell’utente

---

## 9. Periodo di conservazione

I dati sono conservati finché l’utente li mantiene nel proprio database privato.

L’utente può:
- Eliminare dati dall’app o dal database
- Revocare le autorizzazioni Huawei Health Kit
- Disinstallare l’applicazione

---

## 10. Diritti dell’utente (GDPR)

L’utente ha diritto di:

- **Accedere** ai propri dati
- **Rettificare** dati inesatti (anche tramite modifica manuale nell’app)
- **Cancellare** i propri dati
- **Limitare** o **revocare** il consenso alle autorizzazioni Health Kit
- **Opporsi** al trattamento ove applicabile
- **Portabilità** dei dati (esportazione dal database personale)

Per esercitare tali diritti, contattare il titolare tramite i recapiti indicati al §2.

---

## 11. Sicurezza

Sono adottate misure ragionevoli per un ambiente domestico:

- Comunicazione HTTP/HTTPS sulla rete locale
- Accesso al backend limitato alla LAN/VPN personale
- Credenziali e segreti OAuth conservati in variabili d’ambiente sul server, non nel codice pubblico

Nessun sistema è completamente sicuro; l’utente è responsabile della protezione della propria rete domestica.

---

## 12. Minori

L’app non è destinata a minori di 16 anni. Non raccogliamo consapevolmente dati di minori.

---

## 13. Modifiche a questa informativa

Questa informativa può essere aggiornata periodicamente. La data di ultimo aggiornamento è indicata in cima al documento.

In caso di modifiche sostanziali, l’utente sarà informato tramite aggiornamento del documento pubblicato su GitHub.

---

## 14. Dichiarazione importante

FitnessApp è uno strumento di **monitoraggio fitness personale**.  
**Non** sostituisce pareri medici, diagnosi o trattamenti. Consultare sempre un professionista sanitario per decisioni relative alla salute.
