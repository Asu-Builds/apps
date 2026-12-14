# Apps von Asu-Builds (Android)

Download-Seite für die **Android-Apps** von Asu-Builds: https://asu-builds.github.io/apps/

Auf dem Handy in Chrome öffnen, „Herunterladen“ tippen und installieren. Über das Chrome-Menü
„Zum Startbildschirm hinzufügen“ wird die Seite zur App „Asu Apps“.

Die Apps für Windows (PC) installiert und aktualisiert weiterhin **Updately**.

Diese Seite wird erzeugt, nicht von Hand bearbeitet:
`dart run tools/release/page.dart --index-dir <updately-index> --out <dieser Ordner>`
(im privaten Repo `updately`). Sie zeigt nur Releases mit gültig signiertem `release.json`;
die APKs liegen in den Releases-Repos `Asu-Builds/<id>-releases`.
