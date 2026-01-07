# Markus - KI-Assistent von mellow

Markus ist der KI-Assistent der mellow GmbH in Marburg. Er hilft Kunden bei Fragen zu Design, Farben, App- und Web-Entwicklung, Programmierung und berät zu verschiedenen technischen Lösungen.

## 🎯 Funktionen

- **Design & Farbberatung**: Beratung bei der Auswahl von Farben und Formen für verschiedene Branchen
- **App & Web-Entwicklung**: Tipps zu Software und Homepage-Funktionen
- **Programmierung**: Code schreiben, erklären und bei Programmierfragen helfen
- **Beratung**: Konkrete, umsetzbare Tipps basierend auf der Arbeit von mellow
- **Projektbeispiele**: Verweist auf reale Projekte aus dem mellow Portfolio
- **Freundliche Kommunikation**: Professionelle und zuvorkommende Gesprächsführung in Du-Form
- **Responsive Design**: Funktioniert auf allen Geräten

## 🚀 Installation

1. **Dependencies installieren:**
   ```bash
   npm install
   ```

2. **Umgebungsvariablen konfigurieren:**
   Erstellen Sie eine `.env` Datei mit:
   ```
   OPENAI_API_KEY=ihr_openai_api_schlüssel
   PORT=3000
   NODE_ENV=production
   ```

3. **Server starten:**
   ```bash
   npm start
   # oder für Entwicklung:
   npm run dev
   ```

## 📁 Projektstruktur

```
mellowki/
├── server.js              # Node.js Backend mit Express
├── chat-widget.html       # Frontend Chat-Interface
├── package.json           # Dependencies und Scripts
├── vercel.json           # Vercel Deployment-Konfiguration
└── README.md             # Diese Datei
```

## 🔧 API-Endpoints

- `POST /api/chat` - Haupt-Chat-Endpoint
- `POST /api/chat-advanced` - Erweiterter Chat mit Konversationshistorie
- `GET /health` - Server-Status

## 🎨 Design

- **Minimalistisches Schwarz-Weiß Design**
- **ChatGPT-ähnliches Layout**: Vollbild-Interface mit zentrierter Eingabezeile
- **Responsive**: Funktioniert auf Desktop und Mobile

## 🚀 Deployment

### Vercel
1. Verbinden Sie das Repository mit Vercel
2. Setzen Sie die Umgebungsvariablen in Vercel:
   - `OPENAI_API_KEY` (erforderlich)
   - `NODE_ENV=production`
3. Deploy automatisch bei Git-Push

### Lokale Entwicklung
```bash
npm run dev
```

## 📱 Verwendung

1. Öffnen Sie `chat-widget.html` in einem Browser
2. Stellen Sie Ihre Fragen zu Design, Entwicklung oder Programmierung
3. Markus antwortet basierend auf seinem Wissen und verweist auf mellow-Projekte

## 🛠️ Technische Details

- **Backend**: Node.js mit Express
- **AI**: OpenAI GPT-3.5-turbo
- **Frontend**: Vanilla JavaScript mit responsive CSS
- **Styling**: Minimalistisches Schwarz-Weiß Design

## 📞 Support

Bei Fragen oder Problemen wenden Sie sich an:
- **E-Mail**: kontakt@mellow.studio
- **Website**: https://www.mellow.studio

## 🔗 Links

- **Projekte**: https://www.mellow.studio/projekte
- **Leistungen**: 
  - Idee & Konzept: https://www.mellow.studio/idee-konzept
  - Homepages: https://www.mellow.studio/homepage
  - Apps: https://www.mellow.studio/apps
  - Software: https://www.mellow.studio/softwear
  - Brand Design: https://www.mellow.studio/branddesign
  - Industriedesign: https://www.mellow.studio/industriedesign

---

**Entwickelt für mellow GmbH**  
*Markus - Dein KI-Assistent für Design, Entwicklung und Beratung*
