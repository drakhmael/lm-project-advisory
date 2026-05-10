# LM Project Advisory Website

Modernes, mehrsprachiges Webauftritt für LM Project Advisory - Business- und Projektkoordination in Deutschland und international.

## 🎯 Features

- ✅ **Responsive Design** - Mobile-first, optimiert für alle Geräte
- 🌍 **Mehrsprachig** - Deutsch und Englisch mit localStorage-Persistierung
- 📧 **Formspree Integration** - Kontaktformular mit E-Mail-Versand
- ♿ **Barrierefreiheit** - Vollständige WCAG-Konformität
- 🎨 **Modernes UI** - Glasmorphism Header, Smooth Animations
- 📄 **Rechtliche Seiten** - Impressum, Datenschutz, Disclaimer
- ⚡ **Performance** - Optimiert für schnelle Ladezeiten
- 🔒 **UTF-8 Encoding** - Korrekte Umlaute und Sonderzeichen

## 📁 Projektstruktur

```
lm-project-advisory/
├── index.html              # Hauptseite
├── style.css               # Styles
├── script.js               # JavaScript
├── pages/
│   ├── imprint.html        # Impressum
│   ├── privacy.html        # Datenschutzerklärung
│   └── disclaimer.html     # Disclaimer
├── images/                 # Bilder (zu laden)
│   ├── logo-lmpa-light.svg
│   ├── logo-lmpa-dark.svg
│   ├── hamburg-hero.jpg
│   ├── ai-image.jpg
│   ├── icon-consulting.svg
│   ├── icon-coordination.svg
│   ├── icon-documentation.svg
│   ├── icon-international.svg
│   ├── icon-communication.svg
│   └── icon-implementation.svg
└── README.md
```

## 🚀 Erste Schritte

### Voraussetzungen
- Git
- Code Editor (VS Code empfohlen)
- Browser (modern)

### Installation

```bash
# Repository klonen
git clone https://github.com/Drakhmael/lm-project-advisory.git
cd lm-project-advisory

# Lokal öffnen
open index.html
# oder
start index.html
```

## ⚙️ Konfiguration

### Formspree Setup

1. Gehen Sie zu [formspree.io](https://formspree.io)
2. Registrieren Sie sich und erstellen Sie ein neues Projekt
3. Kopieren Sie die **Form ID**
4. Ersetzen Sie in `index.html` Zeile ~312:

```html
<!-- Vorher: -->
<form ... action="https://formspree.io/f/YOUR_FORM_ID" method="POST">

<!-- Nachher: -->
<form ... action="https://formspree.io/f/xyzabc123" method="POST">
```

### Bilder einfügen

Laden Sie folgende Bilder in den `images/` Ordner:
- Logo in Hell- und Dunkelversion (SVG)
- Hero-Bild (JPG, ~1920x1080px)
- AI-Bild (JPG, ~600x600px)
- Service-Icons (SVG, 6 Stück)

## 📱 Responsive Breakpoints

- **Desktop**: > 1180px
- **Tablet**: 640px - 1180px
- **Mobile**: < 640px

## 🌐 Sprachen

- **Deutsch** (Standard)
- **Englisch**

Sprache wird in localStorage gespeichert und bleibt über Neuladungen erhalten.

## ✨ Dunkelmodus

Der Header passt sich dynamisch an den Hintergrund an:
- Dunkle Sektion → Heller Header
- Helle Sektion → Dunkler Header

## 📜 Rechtliche Seiten

Alle notwendigen rechtlichen Seiten sind enthalten:
- **Impressum** (pages/imprint.html)
- **Datenschutzerklärung** (pages/privacy.html) - GDPR konform
- **Disclaimer** (pages/disclaimer.html)

## 🎨 Farben

```css
--navy: #0f2638
--navy-dark: #071b28
--gold: #c6a44a
--gold-dark: #a98232
--white: #ffffff
--stone: #f4f2ee
--text: #101b27
--muted: #66727d
```

## 📊 Performance

- Lazy Loading für Bilder
- Optimierte CSS mit CSS-Variablen
- Minimal JavaScript
- Keine externen Abhängigkeiten (außer Google Fonts)

## 🔐 Datenschutz

Diese Website sammelt nur notwendige Daten:
- **Kontaktformular**: Name, E-Mail, Betreff, Nachricht (über Formspree)
- **Cookies**: Nur Session-Cookies für Spracheinstellung
- **Tracking**: Keine Analyse-Tools aktiviert

## 🚢 Deployment

### GitHub Pages

```bash
# In Repository-Einstellungen:
# Settings → Pages → Source → main branch
# Website wird verfügbar unter: https://Drakhmael.github.io/lm-project-advisory/
```

### Vercel

```bash
# Verbinden Sie das Repository mit Vercel
# Automatisches Deployment bei jedem Push
```

### Netlify

```bash
# Drag & Drop Ordner auf netlify.com
# oder verbinden Sie das GitHub-Repository
```

## 🐛 Troubleshooting

### Umlaute werden nicht korrekt angezeigt
- Überprüfen Sie, dass alle Dateien in UTF-8 codiert sind
- Prüfen Sie das `<meta charset="UTF-8" />` Tag

### Formular funktioniert nicht
- Überprüfen Sie die Formspree Form ID
- Prüfen Sie die Browser Console auf Fehler
- Testen Sie mit einem Test-Submit

### Responsive Design bricht
- Überprüfen Sie die Viewport Meta Tags
- Prüfen Sie CSS Media Queries
- Testen Sie im DevTools Device Mode

## 📞 Support

Für Fragen oder Probleme kontaktieren Sie:
- **E-Mail**: info@lm-project-advisory.com
- **Telefon**: +49 40 123 456 789
- **Website**: https://lev-miller.de

## 📄 Lizenz

© 2026 LM Project Advisory UG (haftungsbeschränkt). Alle Rechte vorbehalten.

## 👨‍💻 Entwickler

Diese Website wurde mit modernen Web-Standards entwickelt und wird regelmäßig aktualisiert.
