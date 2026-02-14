![Logo](admin/welcome.png)

# NexoWatt.welcome ⚡🍃

NexoWatt‑gebrandete Welcome/Startseite – basierend auf dem ioBroker Adapter **welcome** (MIT‑Lizenz).  
Enthält dein **NexoWatt EMS Logo**, ein **grünes NexoWatt‑Theme** und **UI‑Texte mit „NexoWatt“ statt „ioBroker“**.

## Funktionen
- Zentrale Startseite mit Links zu Web-/Admin‑Instanzen (wie beim originalen *welcome* Adapter)
- NexoWatt Branding: Logo/Favicon, Farben/Theme, Titel/Manifest
- Läuft als ioBroker Adapter `welcome` (Codebasis ist ein Fork/Derivat)

## Install / Entwicklung (lokal)
```bash
npm install
npm run build
```

## Aufruf im Browser
- Standardmäßig: `http://<IP-ODER-HOSTNAME>:<PORT>/`  
  (PORT stellst du in der Adapter‑Konfiguration ein)

### „Nur NexoWatt eintippen“ – geht das?
Ja, **aber** nur wenn dein Netzwerk den Namen auch auflöst (DNS/Hostname). Typische Wege:

1) **Hostname + mDNS (.local)**  
   - Setze den Hostnamen deines ioBroker‑Servers z. B. auf `nexowatt`
   - Dann funktioniert oft: `http://nexowatt.local:<PORT>/`

2) **Router / lokales DNS**  
   - Im Router eine DNS‑Zuordnung `nexowatt → 192.168.x.x` anlegen  
   - Danach: `http://nexowatt:<PORT>/` (oder ohne Port, wenn du Port 80 nutzt)

3) **Hosts‑Datei (pro Gerät)**  
   - Windows: `C:\Windows\System32\drivers\etc\hosts`  
   - macOS/Linux: `/etc/hosts`  
   - Eintrag: `192.168.x.x  nexowatt`  
   - Danach: `http://nexowatt:<PORT>/`

👉 Wenn du **ohne Port** (`http://nexowatt/`) willst, muss der Dienst auf **Port 80** laufen  
oder ein **Reverse Proxy** (nginx/traefik) von 80/443 auf den Adapter‑Port weiterleiten.

## Repo‑Hinweis (GitHub)
Einige Felder enthalten absichtlich Platzhalter (z. B. `YOUR_GITHUB_ORG`), damit du nach dem Upload
die Links bequem an dein eigenes Repository anpassen kannst.

## Lizenz / Herkunft
MIT License. Codebasis abgeleitet von **ioBroker.welcome** (Copyright/License bleibt erhalten).
