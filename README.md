# travel-planner-ai

Eine visuelle KI-gestützte Reiseplanungs-App für Einzelpersonen und Paare.  
Die App hilft dabei, von einer groben Reiseidee zu einer konkret umsetzbaren Reise zu kommen.

Der Fokus liegt nicht nur auf der finalen Organisation, sondern schon auf der frühen Phase der Reiseplanung:
Welche Reiseform passt zu einem Ziel? Welche Varianten gibt es? Wie wird daraus Schritt für Schritt ein konkreter Plan?

---

## Produktidee

`travel-planner-ai` ist eine Kombination aus:

- KI-Reiseberater
- visueller Inspirationsplattform
- strukturiertem Reiseplanungs-Dashboard

Nutzer können entweder mit einem konkreten Reiseziel starten, z. B. `Island`, oder mit einem Reisewunsch wie `Wochenende in Holland`.

Die App führt durch drei Planungsphasen:

1. **Ideenphase**  
   Aus einem Ziel oder Reisewunsch entstehen automatisch 3–4 Reisevarianten, die visuell dargestellt und direkt verglichen werden können.

2. **Konkrete Planung**  
   Eine ausgewählte Variante wird in einen belastbaren Reiseplan überführt, z. B. mit Reisezeit, Route, Unterkunft, Transport und Budget.

3. **Finale Planung**  
   Die Reise wird finalisiert und vor Ort weiter geplant, z. B. mit Buchungen, Tagesplanung, Restaurants, Checkliste und Notizen.

---

## Zielgruppe

- Einzelpersonen
- Paare

---

## Produktversprechen

**Von der Idee zur umsetzbaren Reise.**

---

## MVP-Fokus

Die erste Version soll den Kern der App beweisen:

- Übersicht aller Reisen in **„Meine Reisen“**
- neue Reise starten
- Auswahl zwischen **Zielreise** und **Kurztrip / Wochenende**
- Reiseziel oder Reisewunsch eingeben
- Fokus der Reise auswählen
- 3–4 KI-generierte Reisevarianten anzeigen
- Reisevarianten visuell vergleichen
- eine Variante auswählen
- Variante in ein Planungs-Dashboard überführen
- Fortschrittsstatus sichtbar machen

### Noch nicht Teil des MVP

- Login / Auth
- echte Flug- oder Hotel-APIs
- Kollaboration
- lernende Personalisierung
- komplexe Kartenlogik
- Dokumentenupload
- Mobile App

---

## Geplante Hauptbereiche

- **Meine Reisen**
- **Neue Reise starten**
- **Ideenphase**
- **Konkrete Planung**
- **Finale Planung**
- **Persönliche Reisepräferenzen** (später)

---

## Geplanter Tech-Stack

- **Frontend:** React + Vite
- **Styling:** Tailwind CSS
- **State:** zunächst lokaler State / Mockdaten
- **Backend / Daten:** später Firebase
- **KI-Integration:** später API-Anbindung für Reisevarianten

---

## Projektstruktur

Geplante Struktur:

```text
docs/
design/
src/
public/
