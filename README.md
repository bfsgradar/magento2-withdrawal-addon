# Zusatzmodul für den Magento-Widerrufsbutton von Zwernemann (§ 356a BGB)

*English below.*

Das kostenlose Modul [zwernemann/module-withdrawal](https://github.com/Zwernemann/magento2-withdrawl) bringt die Widerrufsfunktion in Magento 2. Dieses kleine Zusatzmodul schließt drei Lücken von Version 1.9.6, ohne dessen Dateien zu ändern:

1. **Link „Vertrag widerrufen“ im Footer** (Block `footer_links`, in Luma vorhanden) auf das Formular für Gäste.
2. **Gastbestellungen trotz Anmeldung widerrufen:** Bisher lehnt das Modul das Absenden mit „Sie sind nicht berechtigt, diese Bestellung zu widerrufen“ ab ([Issue 78](https://github.com/Zwernemann/magento2-withdrawl/issues/78)).
3. **Beschriftungen für Screenreader** an Auswahlkästchen und Mengenfeldern beim Teilwiderruf ([Issue 77](https://github.com/Zwernemann/magento2-withdrawl/issues/77)).

## Installation

```bash
composer require bfsgradar/module-withdrawal-addon
bin/magento module:enable Zwernemann_Withdrawal Bfsgradar_WithdrawalAddon
bin/magento setup:upgrade
```

Composer installiert das Modul von Zwernemann mit. Im Produktivmodus danach `setup:di:compile` und `setup:static-content:deploy de_DE`, zum Schluss `cache:flush`.

**Sie nutzen die Abspaltung `run-as-root/module-withdrawal`?** Composer lehnt das Zusatzmodul dann ab, weil es das Original verlangt. Kopieren Sie stattdessen die Dateien nach `app/code/Bfsgradar/WithdrawalAddon/`. Formular, Templates und Konfiguration von 1.9.6-p1 sind mit dem Original 1.9.6 identisch (Quelltext am 25.12.2026 verglichen, nicht im Shop getestet).

Entfernen: `bin/magento module:disable Bfsgradar_WithdrawalAddon`, dann `composer remove bfsgradar/module-withdrawal-addon` und `setup:upgrade`. Das Zusatzmodul legt keine Daten an.

## Das bleibt von Hand

- **Frist erhöhen:** Die Vorgabe von 14 Tagen zählt ab dem Versand, die gesetzliche Frist beginnt in der Regel erst mit dem Erhalt der Ware.
- **Texte:** „Widerruf absenden“ im Theme durch „Widerruf bestätigen“ ersetzen.
- **Hervorheben:** § 356a Abs. 1 BGB verlangt „hervorgehoben platziert“. Gestalten Sie den Footer-Link per CSS als Button: [Anleitung](https://bfsgradar.de/ratgeber/widerrufsbutton-onlineshop?utm_source=github#hervorheben)
- **Hyvä:** Den Footer-Link im Footer-Template ergänzen. Mit Hyvä haben wir das Zusatzmodul nicht getestet.

Schritt für Schritt, mit Testergebnissen: [Ratgeber Widerrufsbutton, Abschnitt Magento 2](https://bfsgradar.de/ratgeber/widerrufsbutton-onlineshop?utm_source=github#magento). Ob der Button im eigenen Shop gefunden wird, zeigt der [kostenlose Prüfer](https://bfsgradar.de/tools/widerrufsbutton-pruefen?utm_source=github).

Getestet am 25.12.2026 mit Mage-OS, PHP 8.3, Luma und Modul 1.9.6. Zuerst in einer Testumgebung einrichten. MIT-Lizenz, keine Rechtsberatung. Von [BFSG-Radar](https://bfsgradar.de/?utm_source=github), nicht verbunden mit Zwernemann.

## English

Add-on for the free EU withdrawal button module [zwernemann/module-withdrawal](https://github.com/Zwernemann/magento2-withdrawl) (Magento 2 / Mage-OS). It adds a footer link to the guest form, lets logged-in customers withdraw from guest orders, and gives the partial-withdrawal fields accessible names. It does not modify the original module. Tested with Luma, not with Hyvä. If you use the fork `run-as-root/module-withdrawal`, Composer refuses this add-on; copy the files to `app/code/Bfsgradar/WithdrawalAddon/` instead (source compared, not tested in a shop). The footer label is German; change it in `view/frontend/layout/default.xml` or translate “Vertrag widerrufen” in your theme. Not legal advice.
