# Event-Countdown (27.01.2027)

Eine minimalistische, dunkle Countdown-Website für GitHub Pages — ohne Frameworks oder Build-Schritt.

## Anpassen

Öffne `index.html` und passe den `CONFIG`-Block im `<script>`-Bereich an:

```js
const CONFIG = {
  title: "Mein Event",
  subtitle: "Der Countdown läuft. Schon bald geht es los.",
  badgeText: "27. Januar 2027",
  footerText: "27.01.2027 · 00:00 Uhr (MEZ)",
  doneMessage: "Es ist soweit!",
  targetDate: "2027-01-27T00:00:00+01:00",
};
```

## Veröffentlichen auf GitHub Pages

1. Neues öffentliches Repository auf [github.com/new](https://github.com/new) anlegen.
2. `index.html` (und optional diese `README.md`) in das Repository hochladen.
3. Unter **Settings → Pages** als Source **Deploy from a branch** wählen, Branch `main` und Ordner `/ (root)` auswählen und auf **Save** klicken.
4. Nach ca. 1–2 Minuten ist die Seite unter `https://<dein-benutzername>.github.io/<repo-name>/` erreichbar.
