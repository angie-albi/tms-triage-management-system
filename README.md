<div align="center">
  <h1>🏥 TMS – Triage Management System</h1>
  <p>
    Sistema software gestionale desktop per l'ottimizzazione dei flussi di pronto soccorso: dall'accettazione e triage fino alla visita medica e refertazione.
    <br />
    <br />
    <img src="https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 21">
    <img src="https://img.shields.io/badge/JavaFX-21-FF0000?style=for-the-badge&logo=java&logoColor=white" alt="JavaFX 21">
    <img src="https://img.shields.io/badge/SQLite-JDBC-07405E?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite">
    <img src="https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apache-maven&logoColor=white" alt="Maven">
    <img src="https://img.shields.io/badge/JUnit_5-25A162?style=for-the-badge&logo=junit5&logoColor=white" alt="JUnit 5">
  </p>
</div>

---

## 🧐 Di cosa si tratta?

**TMS (Triage Management System)** è un gestionale ospedaliero progettato per digitalizzare e coordinare l'intero ciclo di vita del paziente all'interno di un reparto di pronto soccorso, gestendo tre profili utente distinti (**Segreteria**, **Medici** e **Pazienti**).

Le funzionalità principali includono:
- **Accettazione & Triage Digitale:** Creazione ticket e assegnazione di codici colore e priorità clinica.
- **Gestione Code e Smistamento Reparti:** Instradamento automatico verso i reparti competenti (Cardiologia, Ortopedia, Chirurgia Generale, Medicina Interna, Neurologia).
- **Calendario e Prenotazione Visite:** Pianificazione degli appuntamenti in base ai turni del personale medico.
- **Refertazione & Storico Clinico:** Emissione, archiviazione e consultazione dei referti post-visita.
- **Persistenza Locale:** Database relazionale **SQLite** con inizializzazione e popolamento automatico al primo avvio.

---

## 🏗️ Architettura, Testing e Documentazione

Il progetto è strutturato seguendo il pattern architetturale **MVC (Model-View-Controller)** abbinato al pattern **DAO (Data Access Object)** per isolare la logica di persistenza JDBC:

- **Separazione delle responsabilità:** Viste dichiarative in **FXML** (`gui.vista`), controller dedicati alla UI (`controller`), servizi di dominio (`model`) e layer di accesso ai dati (`model/dao`).
- **Gestione granulare degli errori:** 8 classi di eccezioni personalizzate (`model.exception`) per validare ogni entità di dominio (Ticket, Paziente, Dottore, Visita, Referto, Reparto, Segretario, Utente).
- **Affidabilità verificata:** Suite di **14 classi di test automatici** sviluppate con **JUnit 5** (`model.test`) a copertura dei servizi applicativi e della logica di business.
- **Documentazione tecnica completa:** L'intero ciclo di vita del software è documentato nella root della repository:
  - 📄 [Documento di Visione](./TMS_-_Triage_Management_System_Documento_di_Visione.pdf)
  - 📄 [Analisi dei Requisiti](./TMS_-_Triage_Management_System_Requisiti.pdf)
  - 📄 [Documento di Progettazione](./TMS_-_Triage_Management_System_Documento_di_Progettazione.pdf)
  - 📄 [Documento di Implementazione](./TMS_-_Triage_Management_System_Documento_di_implementazione.pdf)

---

## 📂 Struttura del Progetto

```text
tms-triage-management-system/
├── 📄 TMS_-_Triage_Management_System_Documento_di_Visione.pdf
├── 📄 TMS_-_Triage_Management_System_Requisiti.pdf
├── 📄 TMS_-_Triage_Management_System_Documento_di_Progettazione.pdf
├── 📄 TMS_-_Triage_Management_System_Documento_di_implementazione.pdf
└── 📁 TMS/
    ├── 📄 pom.xml                    # Configurazione Maven e dipendenze (JavaFX, SQLite, JUnit 5)
    └── 📁 src/
        ├── 📁 main/
        │   └── 📄 Main.java          # Entry point principale dell'applicazione
        ├── 📁 gui.vista/             # GuiMain.java e interfacce FXML (Accettazione, Triage, Dottore, ecc.)
        ├── 📁 controller/            # Controller MVC (Login, Menu, Prenotazione, Triage)
        ├── 📁 model/
        │   ├── 📁 dao/               # Data Access Objects (TicketDao, PazienteDao, DottoreDao, VisitaDao, ...)
        │   ├── 📁 pojo/              # Entità di dominio (Ticket, Paziente, Dottore, Referto, Reparto, ...)
        │   └── 📄 *Service.java      # Logica di business (LoginService, CalendarioService, PrenotazioneVisitaService)
        ├── 📁 model.exception/       # Eccezioni custom di dominio
        ├── 📁 model.test/            # Suite di test automatici JUnit 5 (14 classi di test)
        └── 📁 dbManager/             # Connessione SQLite (db.java) e seed iniziale (dbPopolate.java)
```

---

## ⚙️ Installazione, Test e Avvio

### Prerequisiti
- **Java JDK 21**
- **Apache Maven** (o IDE con supporto Maven integrato come IntelliJ IDEA / Eclipse)

### 1. Clona la repository
```bash
git clone https://github.com/angie-albi/tms-triage-management-system.git
cd tms-triage-management-system/TMS
```

### 2. Esegui la suite di test (JUnit 5)
Dalla directory `TMS/` (dove risiede il file `pom.xml`), puoi verificare il corretto funzionamento dei test automatici con:
```bash
mvn test
```

### 3. Avvia l'applicazione da IDE
1. Apri la cartella `TMS` come progetto Maven nel tuo IDE (IntelliJ IDEA consigliato) verificando che l'SDK sia impostato su **Java 21**.
2. Esegui la classe wrapper **`src/main/Main.java`** (progettata per inizializzare correttamente il runtime JavaFX senza errori di caricamento moduli).

```java
// Percorso: TMS/src/main/Main.java
public class Main {
    public static void main(String[] args) {
        GuiMain.main(args);
    }
}
```

> **Nota:** Al primo avvio viene generato e popolato automaticamente il database locale `tms.db` tramite `dbManager/dbPopolate.java`.

### 4. Build del pacchetto (`.jar`)
Per compilare e generare il pacchetto nella cartella `TMS/target/`:
```bash
mvn clean package
```
*(Per l'esecuzione da riga di comando fuori dall'IDE, includere le librerie JavaFX nel `--module-path`).*

---

## 🔐 Credenziali di Accesso (Dati di Test)

Il database viene pre-popolato con le seguenti utenze per testare tutti i flussi applicativi:

### 1. Personale di Segreteria (Accettazione e Triage)
| Ruolo | ID Utente (Login) | Nome |
| :--- | :---: | :--- |
| **Segretario** | `100` | segretario |

### 2. Personale Medico (Dottori)
| Reparto | ID Utente (Login) | Nome Dottore | Matricola | Turno |
| :--- | :---: | :--- | :---: | :--- |
| **Cardiologia** | `1` | Dr. Mario Rossi | DOC001 | Mattina |
| **Ortopedia** | `2` | Dr. Luca Bianchi | DOC002 | Pomeriggio |
| **Chirurgia Gen.** | `3` | Dr. Elena Verdi | DOC003 | Notte |
| **Medicina Int.** | `4` | Dr. Gregory House | DOC004 | H24 |
| **Neurologia** | `5` | Dr. Stephen Strange | DOC005 | Reperibile |

### 3. Pazienti (Consultazione Storico)
| ID Utente | Nome | Codice Fiscale |
| :---: | :--- | :--- |
| `10` | Luigi Paziente | `LGUPAZ95B15F205X` |
| `11` | Anna Neri | `NNANRI50M70L219K` |

---

## 👥 Autori

Progetto realizzato in team per il corso di **Ingegneria del Software** (Università del Piemonte Orientale):
- **Riccardo Accatino**
- **Francesco Dappiano**
- **Angie Albitres**
