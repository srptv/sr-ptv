# SR PTV Digital Signage

SR PTV ist eine Digital Signage Lösung basierend auf Xibo Open Source.

## 🚀 Deployment auf Render.com

### Voraussetzungen
- GitHub Account
- Render.com Account (kostenlos)

### Schnellstart

1. **Repository zu GitHub pushen**
   ```bash
   git remote add origin https://github.com/DEIN-USERNAME/sr-ptv.git
   git push -u origin develop
   ```

2. **Auf Render.com deployen**
   - Gehe zu [render.com](https://render.com)
   - Klicke auf "New +" → "Blueprint"
   - Verbinde dein GitHub Repository
   - Render erkennt automatisch die `render.yaml`
   - Klicke auf "Apply"

3. **Umgebungsvariablen konfigurieren**
   Nach dem Deployment, setze folgende Variablen in Render Dashboard:
   - `CMS_SERVER_NAME`: Deine Render.com URL (z.B. `sr-ptv.onrender.com`)
   - `CMS_SMTP_SERVER`: SMTP Server (optional, für E-Mails)
   - `CMS_SMTP_USERNAME`: SMTP Username (optional)
   - `CMS_SMTP_PASSWORD`: SMTP Passwort (optional)
   - `CMS_SMTP_FROM`: Absender E-Mail (optional)

4. **Erste Anmeldung**
   - Öffne deine Render.com URL
   - Folge dem Installationsassistenten
   - Erstelle einen Admin-Account

## 📱 Display-Macs konfigurieren

Auf jedem Mac, der als Display dienen soll:

1. Browser öffnen (Chrome/Firefox/Safari)
2. Zu deiner SR PTV URL navigieren
3. Als Display anmelden
4. Vollbild-Modus aktivieren (F11 oder Cmd+Shift+F)

### Auto-Start beim Booten (macOS)

```bash
# Chrome im Kiosk-Modus starten
open -a "Google Chrome" --args --kiosk "https://deine-sr-ptv-url.onrender.com/display"
```

Füge dies zu den Systemeinstellungen > Benutzer > Anmeldeobjekte hinzu.

## 🔧 Entwicklung

### Lokal mit Docker

```bash
docker-compose up
```

Öffne http://localhost

## 📝 Lizenz

Basierend auf Xibo, lizenziert unter AGPLv3.

## 🆘 Support

Für Xibo-spezifische Fragen: [Xibo Community](https://community.xibo.org.uk/)

---

**SR PTV** - Digital Signage made simple
