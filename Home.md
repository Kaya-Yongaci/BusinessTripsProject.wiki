# 📘 Projekt-Dokumentation – Business-Trip Buchungsseite

## 🗂️ Dokumentationsvorbereitung

**Projektname:** BusinessTripNow  
**Ziel:** Entwicklung einer Website zur Buchung von Business-Reisen  
**Zielgruppe:** Unternehmen & Geschäftsreisende  
**Dokumentiert mit:** [IPERKA-Modell](https://de.wikipedia.org/wiki/IPERKA)

> ⚠️ Eine ausführliche IPERKA-Einzeldokumentation findest du hier:  
> 👉 [IPERKA-Einzeldoku](./IPERKA_DOKU.md)

---

## 🧠 1. **Informieren**

**Projektidee:**  
Eine Plattform zur Buchung von Geschäftsreisen, die Flug, Hotel und Meetingräume vereint.

**Ziele:**  
- Einfache Buchungsprozesse  
- Integration mit Drittanbieter-APIs  
- Mobilfreundliches, modernes Design  
- Nutzerverwaltung (Admin, HR, User)

**Zielgruppe:**  
- Kleine und mittlere Unternehmen  
- Geschäftsreisende, HR-Abteilungen

**Technologien:**  
- **Frontend:** React  
- **Backend:** Node.js (Express)  
- **Datenbank:** MongoDB  
- **APIs:** Amadeus Travel API, Booking API  
- **Deployment:** Vercel (Frontend), Render (Backend)

---

## 🧾 2. **Planen**

### Aufgabenübersicht:

| Woche | Aufgaben                                   |
|-------|--------------------------------------------|
| 1     | Marktanalyse, Zielgruppenanalyse, Anforderungen |
| 2     | Mockups, technische Planung, Toolwahl       |
| 3–5   | Entwicklung der Hauptfunktionen             |
| 6     | Testphase & Fehlerbehebung                  |
| 7     | Dokumentation, Feedback, Abschlusspräsentation |

### Tools für Planung:
- Trello für Aufgabenmanagement  
- Figma für UI-Design  
- GitHub für Versionierung

---

## 🛠️ 3. **Entscheiden**

### Getroffene Entscheidungen:

| Bereich     | Entscheidung                    | Begründung                                         |
|-------------|----------------------------------|----------------------------------------------------|
| Frontend    | React                            | Hohe Flexibilität, Component-basierte Entwicklung  |
| Backend     | Express + Node.js                | Leichtgewichtig, REST-freundlich                   |
| Datenbank   | MongoDB                          | Schnell, NoSQL, gut für dynamische Daten           |
| API         | Amadeus Travel API               | Umfassende Flugdaten & Reiseinformationen          |
| Hosting     | Vercel / Render                  | Einfache CI/CD & kostenlose Stufen verfügbar       |

---

## 👨‍💻 4. **Realisieren**

### Umgesetzte Funktionen:
- Benutzerregistrierung / Login (JWT)
- Suchformular für Flüge & Hotels
- Echtzeit-Suchergebnisse über API
- Buchungsformular mit Bestätigungsmail
- Admin-Dashboard mit Übersicht

### Screenshots / Beispielansichten:
> *(Hier kannst du Bilder oder Links zu Bildern im Wiki einfügen)*

```md
![Startseite](./images/startseite.png)
![Suchmaske](./images/suchmaske.png)
