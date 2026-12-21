# Bank of America — MoneyMoney-Erweiterung

Konten und Umsätze von Bank of America in MoneyMoney.

Version: **0.94** (Beta)
Repository: https://github.com/rosch100/Bank-of-America-MoneyMoney
Gemeinsame Infos: https://github.com/rosch100/moneymoney-extensions

## Installation

Website-Download (signiert, Version **0.93**):
[moneymoney.app/extensions](https://moneymoney.app/extensions/)

Aus diesem Repository (unsigniert, Version **0.94**, Signatur ausstehend):
[Bank of America.lua](https://raw.githubusercontent.com/rosch100/Bank-of-America-MoneyMoney/main/Bank%20of%20America.lua)

Nutzt `MM.base64` / `MM.base64decode`. Datei nach
`~/Library/Containers/com.moneymoney-app.retail/Data/Library/Application Support/MoneyMoney/Extensions`
kopieren, oder im Klon `./link_ext.sh` ausführen.

Entwicklungs-Plugins ohne gültige Signatur: MoneyMoney-**Beta**, Signaturprüfung unter
*MoneyMoney → Einstellungen → Erweiterungen* ausschalten.

## Einrichten

*Konto hinzufügen* → *Andere* → **Bank of America**.

Anmeldung derzeit per Cookie-Import: Im Browser einloggen, Cookies mit
dem MoneyMoney Helper kopieren und als Passwort einfügen (`COOKIE:…`).
Schritt-für-Schritt: [Hub — Cookie-Import](https://github.com/rosch100/moneymoney-extensions#cookie-import-beta-extensions).

## Nutzung

Nach dem Einrichten den Zugang in MoneyMoney aktualisieren. Läuft die Sitzung ab
oder ist der Cookie-Import ungültig, öffnet MoneyMoney erneut den
Anmeldedialog. Frische Cookies kopieren und als `COOKIE:…`-Passwort eintragen.
Kontoauszüge können über die Kontoauszugsfunktion von MoneyMoney abgerufen
werden.

## Bekannte Einschränkungen

Stand: 5. November 2026

- **Kein direkter Passwort-Login.** Die Anmeldeseite verlangt Daten aus dem JavaScript der Seite
  (Anti-Fraud: BioCatch, ThreatMetrix, Script-Hashes). Diese lassen sich mit reinem HTTP nicht
  nachbilden. Für einen Direct-Login fehlt außerdem die Engine-API `WebbankingBrowser` in MoneyMoney
  ([Details](https://github.com/rosch100/moneymoney-extensions/blob/main/docs/ENGINE-API-GAPS.md)).
  Die Anmeldung läuft deshalb über importierte Cookies. Bei einer abgelaufenen Sitzung
  fordert die Extension über den normalen MoneyMoney-Anmeldedialog einen neuen
  Cookie-Import an.
- **Kurze Sitzungsdauer.** Die BoA-Seite beendet eine Sitzung nach etwa 10 Minuten ohne Aktivität.
  Die Warnung „Your session is about to time out“ erscheint etwa 8 Minuten nach der letzten Aktivität.
  Die 10 Minuten stammen aus der Einstellung `timeoutInterval` der gespeicherten BoA-Seite
  (`warnRatio` 0.8). Im Browser wurde eine Restzeit von 1 Min. 46 Sek. beobachtet.
- **Cookies veralten schnell.** Ein Cookie-Import, der Tage alt ist, ist in aller Regel abgelaufen.
  Die Cookies deshalb kurz vor dem Abruf kopieren und ins Passwortfeld einfügen.
  Die Extension speichert Import-Cookies nicht dauerhaft.
- **Abgelaufene Sitzung.** Meldet BoA die Sitzung als abgelaufen, öffnet die Extension
  den MoneyMoney-Anmeldedialog. Dort neue Cookies als `COOKIE:…` ins Passwortfeld
  eintragen. So können abgelaufene oder unvollständige Import-Cookies ersetzt werden.
- **Verbindung mit Cookie-Jar bleibt gespeichert.** Das Verbindungsobjekt liegt in `LocalStorage` und
  wird beim nächsten Abruf wiederverwendet. Vermutlich braucht die Extension das, damit Cookies
  zwischen Anmeldung und Kontoabruf erhalten bleiben. Das ist nicht per Test belegt. Der Jar enthält
  damit Sitzungs-Cookies, die über den Abruf hinaus gespeichert sind. Diese sind nach etwa
  10 Minuten ohne Aktivität ungültig.

Live-Test am 2. November 2026: Ein Abruf mit gespeicherter Sitzung war erfolgreich (3 Umsätze).

## Fehler & Ideen

Issues bitte über GitHub melden:
[Neues Issue](https://github.com/rosch100/Bank-of-America-MoneyMoney/issues/new/choose).
Keine MoneyMoney-Logdateien anhängen — Details stehen im Bug-Formular.

## Buy me a coffee

Gefällt dir diese Erweiterung? Dann lade mich gerne auf einen Kaffee ein! ☕ Deine Unterstützung hilft mir dabei, weiter an coolen Features zu arbeiten.

[![Buy Me A Coffee](https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=&slug=rosch100&button_colour=FFDD00&font_colour=000000&font_family=Cookie&outline_colour=000000&coffee_colour=ffffff)](https://buymeacoffee.com/rosch100)

## Lizenz

MIT — siehe [LICENSE](LICENSE).
