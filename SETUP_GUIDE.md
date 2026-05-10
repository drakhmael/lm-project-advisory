# Setup Guide - LM Project Advisory Website

## 📋 Schnellstart

### Schritt 1: Repository klonen

```bash
git clone https://github.com/Drakhmael/lm-project-advisory.git
cd lm-project-advisory
```

### Schritt 2: Formspree konfigurieren

Dies ist der WICHTIGSTE Schritt für das Kontaktformular!

#### 2a. Formspree Account erstellen

1. Gehen Sie zu https://formspree.io
2. Klicken Sie auf "Sign Up" (oder "Get Started")
3. Registrieren Sie sich mit E-Mail
4. Bestätigen Sie Ihre E-Mail

#### 2b. Neues Projekt erstellen

1. Nach dem Login: "New Project" oder "Create Form"
2. Geben Sie einen Namen ein: "LM Project Advisory Contact"
3. Wählen Sie "Email" als Benachrichtigungsmethode
4. Geben Sie an: `info@lm-project-advisory.com`
5. Klicken Sie "Create"

#### 2c. Form ID kopieren

1. Sie sehen jetzt einen Code wie:
   ```html
   <form action="https://formspree.io/f/mzydqzva" method="POST">
   ```

2. Kopieren Sie die ID nach `/f/`: **mzydqzva** (bei Ihnen wird es anders sein!)

#### 2d. index.html aktualisieren

1. Öffnen Sie `index.html` in Ihrem Code Editor
2. Suchen Sie nach Zeile ~312 (Strg+F: "YOUR_FORM_ID")
3. Ersetzen Sie:

```html
<!-- Alt: -->
<form class="modal-form" id="consultationForm" action="https://formspree.io/f/YOUR_FORM_ID" method="POST">

<!-- Neu (Beispiel): -->
<form class="modal-form" id="consultationForm" action="https://formspree.io/f/mzydqzva" method="POST">
```

4. Speichern Sie die Datei

### Schritt 3: Bilder einfügen

Erstellen Sie einen `images/` Ordner und laden Sie folgende Bilder:

#### Notwendig (Pflicht):
- `logo-lmpa-light.svg` - Logo auf dunklem Hintergrund
- `logo-lmpa-dark.svg` - Logo auf hellem Hintergrund
- `hamburg-hero.jpg` - Hero-Sektionstantenbild (mindestens 1920x1080px)
- `ai-image.jpg` - Bild für Approach-Sektion (mindestens 600x600px)

#### Service-Icons (mindestens 64x64px):
- `icon-consulting.svg`
- `icon-coordination.svg`
- `icon-documentation.svg`
- `icon-international.svg`
- `icon-communication.svg`
- `icon-implementation.svg`

**Tipp**: Falls Sie keine SVG-Icons haben, erstellen Sie einfache Platzhalter-PNGs oder verwenden Sie Online-Icon-Generatoren.

### Schritt 4: Lokal testen

```bash
# Option 1: Mit Live Server (VS Code Extension)
# - Installieren Sie "Live Server" Extension
# - Klick-Rechts auf index.html → "Open with Live Server"

# Option 2: Mit Python
python -m http.server 8000
# Öffnen Sie http://localhost:8000

# Option 3: Mit Node.js
npx http-server
```

### Schritt 5: Testen Sie das Formular

1. Öffnen Sie die Website
2. Klicken Sie auf "Beratung anfragen"
3. Füllen Sie das Formular aus
4. Klicken Sie "Nachricht senden"
5. Sie sollten eine Bestätigung sehen
6. Überprüfen Sie Ihr E-Mail Postfach (info@lm-project-advisory.com)

## 🚀 Deployment

### GitHub Pages (kostenlos)

1. Gehen Sie zu https://github.com/Drakhmael/lm-project-advisory
2. Settings → Pages
3. Source → Branch: **main**, Folder: **/ (root)**
4. Klicken Sie "Save"
5. Nach 1-2 Minuten verfügbar unter: 
   ```
   https://Drakhmael.github.io/lm-project-advisory/
   ```

### Vercel (empfohlen, kostenlos)

1. Gehen Sie zu https://vercel.com
2. Klicken Sie "New Project"
3. Verbinden Sie Ihr GitHub Account
4. Wählen Sie das Repository
5. Klicken Sie "Deploy"
6. Domain wird automatisch generiert: `lm-project-advisory.vercel.app`

### Netlify (kostenlos)

1. Gehen Sie zu https://netlify.com
2. Klicken Sie "Add new site" → "Import an existing project"
3. Wählen Sie GitHub
4. Wählen Sie das Repository
5. Klicken Sie "Deploy site"

## 📝 Benutzerdefinierte Domain

Wenn Sie eine eigene Domain haben (z.B. `lm-project-advisory.de`):

### Bei Vercel:
1. Project Settings → Domains
2. Fügen Sie Ihre Domain hinzu
3. Folgen Sie den DNS-Einstellungen

### Bei Netlify:
1. Domain Settings → Custom Domain
2. Fügen Sie Ihre Domain hinzu
3. Aktualisieren Sie DNS-Records bei Ihrem Provider

## 🔍 SEO Optimierung

Diese Website hat bereits SEO-Basis:
- ✅ Meta-Tags (Title, Description)
- ✅ Struktur (H1, H2, H3)
- ✅ Semantisches HTML
- ✅ Open Graph Tags (können ergänzt werden)

### Zusätzliche Optimierungen:

1. **XML Sitemap** erstellen:
   ```xml
   <!-- sitemap.xml -->
   <?xml version="1.0" encoding="UTF-8"?>
   <urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
     <url>
       <loc>https://lm-project-advisory.de/</loc>
       <changefreq>weekly</changefreq>
     </url>
     <url>
       <loc>https://lm-project-advisory.de/pages/imprint.html</loc>
       <changefreq>monthly</changefreq>
     </url>
   </urlset>
   ```

2. **Google Search Console** verbinden
3. **Google Analytics** hinzufügen

## 🔐 SSL/HTTPS

- ✅ GitHub Pages: Automatisch HTTPS
- ✅ Vercel: Automatisch HTTPS
- ✅ Netlify: Automatisch HTTPS

## 📧 E-Mail-Konfiguration

Die E-Mails werden über Formspree versendet. Sie können mehrere E-Mail-Adressen hinzufügen:

1. Formspree Dashboard → Ihr Project
2. Settings → Notifications
3. Klicken Sie "+" um weitere E-Mail-Adressen hinzuzufügen

## ✏️ Inhalte ändern

Alle Texte sind in `script.js` im `translations` Objekt gespeichert:

```javascript
const translations = {
  de: {
    "nav.home": "Home",
    "nav.services": "Leistungen",
    // ... mehr Übersetzungen
  },
  en: {
    "nav.home": "Home",
    "nav.services": "Services",
    // ... mehr Übersetzungen
  }
};
```

Um Texte zu ändern:
1. Öffnen Sie `script.js`
2. Suchen Sie nach dem Text
3. Bearbeiten Sie sowohl DE als auch EN Version
4. Speichern Sie

## 🎨 Design anpassen

Farben und Variablen in `style.css` (Anfang der Datei):

```css
:root {
  --navy: #0f2638;           /* Dunkles Blau */
  --gold: #c6a44a;           /* Gold-Akzent */
  --white: #ffffff;          /* Weiß */
  --stone: #f4f2ee;          /* Heller Hintergrund */
  /* ... weitere Farben ... */
}
```

## 🐛 Häufige Probleme

### Problem: Formular sendet keine E-Mails
**Lösung**:
- Überprüfen Sie, dass Form ID korrekt ist
- Prüfen Sie, dass Formspree Project aktiv ist
- Testen Sie mit Browser-Konsole (F12) auf Fehler

### Problem: Website sieht auf Handy komisch aus
**Lösung**:
- Überprüfen Sie Viewport Meta Tag
- Testen Sie im DevTools (F12) Device Mode
- Prüfen Sie CSS Media Queries

### Problem: Umlaute werden falsch angezeigt
**Lösung**:
- Überprüfen Sie UTF-8 Encoding in allen Dateien
- Prüfen Sie Meta Charset Tag in HTML

## 📞 Support-Kontakte

- **E-Mail**: info@lm-project-advisory.com
- **Telefon**: +49 40 123 456 789
- **Formspree Support**: https://formspree.io/help

## ✅ Checkliste vor Live-Gehen

- [ ] Formspree Form ID eingefügt
- [ ] Alle Bilder hochgeladen
- [ ] Kontaktformular getestet
- [ ] Alle Links funktionieren
- [ ] Responsive Design getestet
- [ ] Beide Sprachen getestet
- [ ] Rechtliche Seiten aktualisiert
- [ ] SSL/HTTPS aktiviert
- [ ] Google Search Console eingerichtet
- [ ] Mobile-Freundlichkeit überprüft

---

**Viel Erfolg mit Ihrer neuen Website! 🚀**