# Hörhelfer

Eine Web-App, die Gespräche als grosse Untertitel zeigt. Vier Claude-Agenten helfen dabei:

- **Wächter:** schlägt Alarm, wenn du angesprochen oder gefragt wirst oder eine Frist fällt
- **Klarschrift:** bereinigt jeden Satz und macht aus Dialekt Hochdeutsch
- **Protokoll:** hält Themen, Beschlüsse und Aufgaben fest
- **Nachfrage:** zeigt, was unklar war, und schlägt einen Satz zum Nachfragen vor

Läuft auf dem iPhone (Safari) und am Windows-PC (Chrome oder Edge) und lässt sich dort wie eine App installieren.

---

## Teil 1: App online stellen mit GitHub Pages (gratis, ca. 10 Minuten)

1. Auf github.com einloggen und oben rechts **+ → New repository** wählen.
2. Name: `hoerhelfer`. Auf **Public** stellen. **Create repository** klicken.
3. Auf der neuen Seite **uploading an existing file** anklicken.
4. Diese Dateien hineinziehen: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-180.png`, `icon-192.png`, `icon-512.png`, `README.md`.
   Der Ordner `worker` gehört nicht hierher, der kommt in Teil 2.
5. Unten **Commit changes** klicken.
6. Oben **Settings → Pages** öffnen. Unter *Branch* `main` und `/ (root)` wählen und **Save** klicken.
7. Nach etwa einer Minute steht oben die Adresse, zum Beispiel
   `https://DEIN-GITHUB-NAME.github.io/hoerhelfer/`

Ab hier funktionieren die **Untertitel und der Namensalarm** schon, ganz ohne Claude.

## Teil 2: Claude-Agenten einrichten (ca. 15 Minuten)

Der Schlüssel für Claude darf nie in der App stehen, sonst könnte ihn jeder sehen. Darum läuft ein kleiner Zwischendienst bei Cloudflare. Der Gratis-Tarif reicht dafür.

### 2a. Claude-API-Schlüssel holen

1. Auf **console.anthropic.com** ein Konto anlegen.
2. Unter **Billing** Guthaben laden, für den Anfang reichen ein paar Franken.
3. Unter **API Keys** einen Schlüssel erstellen und kopieren. Er beginnt mit `sk-ant-`.
4. Tipp: Unter **Limits** ein Monatslimit setzen, dann gibt es keine Überraschung.

### 2b. Cloudflare Worker anlegen

1. Auf **dash.cloudflare.com** ein Gratis-Konto anlegen.
2. **Workers & Pages → Create → Create Worker** wählen, Name `hoerhelfer`, dann **Deploy**.
3. **Edit code** klicken, den ganzen Inhalt löschen, den Inhalt von `worker/worker.js` einfügen und **Deploy** klicken.
4. Zurück zum Worker: **Settings → Variables and Secrets → Add**
   - Typ *Secret*, Name `ANTHROPIC_API_KEY`, Wert: dein Schlüssel aus 2a
   - Typ *Secret*, Name `APP_TOKEN`, Wert: ein selbst gewähltes, langes Passwort
   - Typ *Text*, Name `ALLOWED_ORIGIN`, Wert: `https://DEIN-GITHUB-NAME.github.io`
     (ohne `/hoerhelfer` und ohne Schrägstrich am Ende)
5. Die Adresse des Workers notieren, zum Beispiel
   `https://hoerhelfer.DEIN-NAME.workers.dev`

### 2c. App mit dem Dienst verbinden

In der App auf **⚙** tippen, die Worker-Adresse und das App-Passwort eintragen und **Speichern** drücken.
Mit **Demo abspielen** lässt sich alles testen, ohne dass jemand spricht.

## Teil 3: Auf den Geräten installieren

**iPhone:** Die Adresse aus Teil 1 in **Safari** öffnen, dann **Teilen → Zum Home-Bildschirm**.
Beim ersten Start Mikrofon und Spracherkennung erlauben.

**Windows:** Die Adresse in **Edge** oder **Chrome** öffnen und rechts in der Adressleiste auf **App installieren** klicken.
Danach gibt es ein eigenes Symbol im Startmenü.

Einstellungen wie Name und Passwort gelten pro Gerät und müssen auf jedem Gerät einmal eingetragen werden.

---

## Gut zu wissen

- **Spracherkennung:** Sie kommt vom Browser, also von Apple, Google oder Microsoft. Die Sprache wird dafür an deren Server geschickt.
  Wie gut Schweizerdeutsch erkannt wird, unbedingt testen. Notfalls in den Einstellungen *Deutsch (Deutschland)* probieren.
- **iPhone als Home-Bildschirm-App:** Falls die Erkennung dort nicht startet, die Adresse direkt in Safari öffnen. Das klappt sicherer.
- **Vibration:** Die gibt es nur auf Android. iPhone und PC lassen den Bildschirm gelb blinken.
- **Bildschirm:** Er bleibt an, solange die App zuhört.
- **Recht:** Vor dem Mitschreiben einer Sitzung alle Beteiligten fragen.
- **Kosten:** GitHub Pages und Cloudflare sind gratis. Die Claude API kostet pro Nutzung.
  Der Wächter nutzt das günstige Modell und fragt höchstens alle 4 Sekunden.
- **Änderungen an der App:** In `sw.js` die Versionsnummer (`hoerhelfer-v1`) erhöhen, sonst zeigen die Geräte noch die alte Version.
