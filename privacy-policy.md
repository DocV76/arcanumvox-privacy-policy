# Informativa sulla Privacy / Privacy Policy
## Arcanum Vox

**Ultima modifica / Last updated:** 12 marzo 2026 / March 12, 2026

---

# 🇮🇹 ITALIANO

## Informativa sulla Privacy

### 1. Titolare del Trattamento

Il Titolare del Trattamento dei dati personali ai sensi del Regolamento UE 2016/679 (GDPR) è:

**Domenico Vacalebre**
Email: d.vacalebre@gmail.com

Per qualsiasi domanda relativa al trattamento dei tuoi dati, puoi contattarci all'indirizzo email sopra indicato.

---

### 2. Dati che NON raccogliamo

Arcanum Vox **non raccoglie, non trasmette e non archivia** i seguenti dati personali:

- Nome, cognome, indirizzo email o numero di telefono
- Dati di posizione geografica
- Foto, video o file multimediali
- Dati di pagamento (gestiti esclusivamente da Apple)
- Dati biometrici
- Account utente o credenziali di accesso

Non è richiesta alcuna registrazione per utilizzare l'app.

---

### 3. Dati archiviati localmente sul dispositivo

L'app salva alcune informazioni **esclusivamente sul tuo dispositivo**, senza trasmetterle a server esterni:

| Dato | Scopo | Dove |
|------|-------|------|
| Diario dei tarocchi (note e stese) | Funzionalità principale dell'app | Hive (locale) |
| Progresso del percorso di apprendimento | Tenere traccia delle lezioni completate | Hive (locale) |
| Stato Premium | Ricordare l'acquisto effettuato | SharedPreferences (locale) |
| Preferenze lingua e notifiche | Personalizzazione | SharedPreferences (locale) |
| Carta del giorno | Mostrare la carta corretta | Hive (locale) |

Questi dati vengono eliminati quando disinstalli l'app.

---

### 4. Servizi Firebase (Google LLC)

L'app utilizza alcuni servizi Firebase di Google LLC, con sede negli Stati Uniti. Google agisce in qualità di **responsabile del trattamento** per conto del Titolare.

#### 4a. Firebase Analytics
Firebase Analytics raccoglie automaticamente informazioni tecniche pseudonime necessarie per il funzionamento del servizio:
- Identificatore istanza app (App Instance ID, pseudonimo non collegato alla tua identità)
- Identificatore dispositivo (IDFV — Identifier for Vendor, assegnato da iOS)
- Modello del dispositivo, versione del sistema operativo, lingua, paese
- Versione dell'app, eventi di primo avvio e sessioni

**Base giuridica:** Interesse legittimo del titolare (art. 6.1.f GDPR) per il miglioramento del servizio.
**Conservazione:** secondo le politiche di Google (di norma 14 mesi).
**Opt-out:** Puoi disabilitare la raccolta dati di Firebase Analytics nelle impostazioni di iOS → Privacy → Pubblicità Apple.

#### 4b. Firebase Firestore
Il database Firestore viene utilizzato in **sola lettura** per caricare i significati delle carte dei tarocchi. Le query sono anonime e non vengono associati dati personali.

#### 4c. Firebase Cloud Messaging (FCM)
Per ricevere le notifiche push giornaliere (carta del giorno), il sistema genera un **token FCM** — un identificatore pseudonimo a livello di dispositivo. Questo token viene trasmesso ai server Google per abilitare la consegna delle notifiche.

**Scopo:** Invio della notifica giornaliera della carta del tarocco.
**Base giuridica:** Consenso (la richiesta di autorizzazione iOS corrisponde al consenso GDPR).
**Come disabilitare:** Impostazioni iOS → Notifiche → Arcanum Vox → disattiva.

**Documentazione Google:** [https://firebase.google.com/support/privacy](https://firebase.google.com/support/privacy)

---

### 5. Funzione Oracolo (Google Gemini API)

La funzione "Chiedi all'Oracolo" utilizza l'API Gemini di Google per generare risposte basate sull'intelligenza artificiale.

**Come funziona:** Quando digiti una domanda e la invii all'Oracolo, il testo viene trasmesso ai server di Google per l'elaborazione tramite modelli di intelligenza artificiale. La risposta viene poi restituita all'app.

**Cosa viene trasmesso:** Solo il testo della domanda che digiti volontariamente.

**⚠️ Avviso importante:** Non inserire mai informazioni personali sensibili nella casella di testo dell'Oracolo (dati sanitari, dati finanziari, informazioni su terze persone, dati identificativi). Le domande vengono elaborate da sistemi automatizzati di Google.

**Base giuridica:** Esecuzione del contratto / interesse legittimo per l'erogazione del servizio richiesto (art. 6.1.b e 6.1.f GDPR).
**Conservazione:** secondo le politiche di Google per le API Gemini.
**Informativa Google:** [https://policies.google.com/privacy](https://policies.google.com/privacy)
**Termini API Gemini:** [https://ai.google.dev/gemini-api/terms](https://ai.google.dev/gemini-api/terms)

---

### 6. Acquisti in-app (Apple StoreKit)

Gli acquisti in-app (Oracle e Premium) sono gestiti interamente da **Apple Inc.** tramite StoreKit. Arcanum Vox non raccoglie, non vede e non archivia alcun dato di pagamento o di carta di credito.

Per informazioni su come Apple gestisce i dati di pagamento: [https://www.apple.com/legal/privacy/](https://www.apple.com/legal/privacy/)

---

### 7. Trasferimento di dati al di fuori dell'UE/SEE

I servizi Google (Firebase Analytics, FCM, Gemini API) trasferiscono dati tecnici pseudonimi verso server situati negli **Stati Uniti**. Google si avvale delle **Clausole Contrattuali Standard (SCC)** approvate dalla Commissione Europea come garanzia adeguata per tali trasferimenti (art. 46 GDPR).

---

### 8. Conservazione dei dati

| Dato | Periodo di conservazione |
|------|--------------------------|
| Dati locali (Hive, SharedPreferences) | Fino alla disinstallazione dell'app |
| Firebase Analytics (identificatori tecnici) | 14 mesi (politica Google) |
| Token FCM | Fino alla revoca delle notifiche o alla reinstallazione |
| Domande all'Oracolo (Gemini) | Elaborate in tempo reale; conservazione secondo le politiche Google Gemini API |

---

### 9. I tuoi diritti ai sensi del GDPR

In qualità di interessato, hai diritto di:

- **Accesso** (art. 15): ottenere conferma del trattamento e copia dei dati
- **Rettifica** (art. 16): correggere dati inesatti
- **Cancellazione** (art. 17): ottenere la cancellazione dei dati ("diritto all'oblio")
- **Limitazione** (art. 18): limitare il trattamento in certi casi
- **Portabilità** (art. 20): ricevere i dati in formato strutturato
- **Opposizione** (art. 21): opporsi al trattamento basato su interesse legittimo
- **Revoca del consenso** (art. 7.3): revocare il consenso in qualsiasi momento senza pregiudizio

Per esercitare i tuoi diritti, contatta: **d.vacalebre@gmail.com**

Risponderemo entro 30 giorni dalla ricezione della richiesta.

---

### 10. Diritto di reclamo

Hai il diritto di proporre reclamo all'autorità di controllo competente. Per gli utenti italiani:

**Garante per la Protezione dei Dati Personali**
Piazza Venezia 11, 00187 Roma
[www.garanteprivacy.it](https://www.garanteprivacy.it)
Tel: +39 06 69677 1

---

### 11. Minori

L'app non è destinata a minori di 13 anni. Non raccogliamo consapevolmente dati di minori. Se sei genitore o tutore e ritieni che tuo figlio abbia fornito dati personali, contattaci a **d.vacalebre@gmail.com**.

---

### 12. Modifiche alla presente informativa

Potremmo aggiornare questa informativa periodicamente. Le modifiche sostanziali verranno comunicate tramite notifica nell'app o aggiornando la data in cima a questo documento. Ti invitiamo a consultare periodicamente questa pagina.

---
---

# 🇬🇧 ENGLISH

## Privacy Policy

### 1. Data Controller

The Data Controller pursuant to EU Regulation 2016/679 (GDPR) is:

**Domenico Vacalebre**
Email: d.vacalebre@gmail.com

For any questions regarding the processing of your data, you may contact us at the email address above.

---

### 2. Data We Do NOT Collect

Arcanum Vox does **not collect, transmit, or store** the following personal data:

- Name, surname, email address, or phone number
- Geographic location data
- Photos, videos, or multimedia files
- Payment data (handled exclusively by Apple)
- Biometric data
- User accounts or login credentials

No registration is required to use the app.

---

### 3. Data Stored Locally on Your Device

The app saves certain information **exclusively on your device**, without transmitting it to external servers:

| Data | Purpose | Where |
|------|---------|-------|
| Tarot diary (notes and spreads) | Core app functionality | Hive (local) |
| Learning path progress | Track completed lessons | Hive (local) |
| Premium status | Remember completed purchase | SharedPreferences (local) |
| Language and notification preferences | Personalization | SharedPreferences (local) |
| Daily card | Display the correct card | Hive (local) |

This data is deleted when you uninstall the app.

---

### 4. Firebase Services (Google LLC)

The app uses certain Firebase services by Google LLC, headquartered in the United States. Google acts as a **data processor** on behalf of the Controller.

#### 4a. Firebase Analytics
Firebase Analytics automatically collects pseudonymous technical information necessary for the service to function:
- App instance identifier (App Instance ID, pseudonymous and not linked to your identity)
- Device identifier (IDFV — Identifier for Vendor, assigned by iOS)
- Device model, operating system version, language, country
- App version, first-launch and session events

**Legal basis:** Legitimate interest of the controller (Art. 6.1.f GDPR) for service improvement.
**Retention:** Per Google's policies (typically 14 months).
**Opt-out:** You can disable Firebase Analytics data collection in iOS Settings → Privacy → Apple Advertising.

#### 4b. Firebase Firestore
The Firestore database is used in **read-only mode** to load tarot card meanings. Queries are anonymous and no personal data is associated.

#### 4c. Firebase Cloud Messaging (FCM)
To receive daily push notifications (card of the day), the system generates an **FCM token** — a pseudonymous device-level identifier. This token is transmitted to Google's servers to enable notification delivery.

**Purpose:** Sending the daily tarot card notification.
**Legal basis:** Consent (the iOS permission prompt constitutes GDPR consent).
**How to disable:** iOS Settings → Notifications → Arcanum Vox → toggle off.

**Google documentation:** [https://firebase.google.com/support/privacy](https://firebase.google.com/support/privacy)

---

### 5. Oracle Feature (Google Gemini API)

The "Ask the Oracle" feature uses Google's Gemini API to generate AI-powered responses.

**How it works:** When you type a question and send it to the Oracle, the text is transmitted to Google's servers for processing by AI models. The response is then returned to the app.

**What is transmitted:** Only the text of the question you voluntarily type.

**⚠️ Important warning:** Never enter sensitive personal information in the Oracle text box (health data, financial data, information about third parties, identifying information). Questions are processed by Google's automated systems.

**Legal basis:** Performance of contract / legitimate interest for delivering the requested service (Art. 6.1.b and 6.1.f GDPR).
**Retention:** Per Google's Gemini API policies.
**Google Privacy Policy:** [https://policies.google.com/privacy](https://policies.google.com/privacy)
**Gemini API Terms:** [https://ai.google.dev/gemini-api/terms](https://ai.google.dev/gemini-api/terms)

---

### 6. In-App Purchases (Apple StoreKit)

In-app purchases (Oracle and Premium) are managed entirely by **Apple Inc.** via StoreKit. Arcanum Vox does not collect, view, or store any payment or credit card data.

For information on how Apple handles payment data: [https://www.apple.com/legal/privacy/](https://www.apple.com/legal/privacy/)

---

### 7. Data Transfers Outside the EU/EEA

Google services (Firebase Analytics, FCM, Gemini API) transfer pseudonymous technical data to servers located in the **United States**. Google relies on **Standard Contractual Clauses (SCCs)** approved by the European Commission as an appropriate safeguard for such transfers (Art. 46 GDPR).

---

### 8. Data Retention

| Data | Retention Period |
|------|-----------------|
| Local data (Hive, SharedPreferences) | Until the app is uninstalled |
| Firebase Analytics (technical identifiers) | 14 months (Google policy) |
| FCM token | Until notifications are revoked or the app is reinstalled |
| Oracle questions (Gemini) | Processed in real time; retention per Google Gemini API policies |

---

### 9. Your Rights under GDPR

As a data subject, you have the right to:

- **Access** (Art. 15): obtain confirmation of processing and a copy of your data
- **Rectification** (Art. 16): correct inaccurate data
- **Erasure** (Art. 17): obtain deletion of your data ("right to be forgotten")
- **Restriction** (Art. 18): restrict processing in certain cases
- **Portability** (Art. 20): receive data in a structured, machine-readable format
- **Objection** (Art. 21): object to processing based on legitimate interest
- **Withdrawal of consent** (Art. 7.3): withdraw consent at any time without prejudice

To exercise your rights, contact: **d.vacalebre@gmail.com**

We will respond within 30 days of receiving your request.

---

### 10. Right to Lodge a Complaint

You have the right to lodge a complaint with the competent supervisory authority.

**For Italian/EU users:**
Garante per la Protezione dei Dati Personali
Piazza Venezia 11, 00187 Roma, Italy
[www.garanteprivacy.it](https://www.garanteprivacy.it)
Tel: +39 06 69677 1

**For users in other EU countries:** contact your national data protection authority.
List of EU DPAs: [https://edpb.europa.eu/about-edpb/about-edpb/members_en](https://edpb.europa.eu/about-edpb/about-edpb/members_en)

---

### 11. Children

The app is not intended for children under 13 years of age. We do not knowingly collect data from children. If you are a parent or guardian and believe your child has provided personal data, please contact us at **d.vacalebre@gmail.com**.

---

### 12. Changes to This Policy

We may update this policy periodically. Material changes will be communicated via in-app notification or by updating the date at the top of this document. We encourage you to review this page periodically.

---

*Arcanum Vox — d.vacalebre@gmail.com*
