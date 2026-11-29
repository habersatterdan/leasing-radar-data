# leasing-radar-data

Automatisch gesammelte Rohdaten aus öffentlichen Listenseiten von E-Auto-Leasing- und Auto-Abo-Portalen (2× täglich).

| Datei | Inhalt |
|---|---|
| `data/latest.json` | alle Angebotskarten des letzten Laufs: `source`, `link`, `text` (sichtbarer Kartentext), grob geparste Felder `rate_guess`, `km_values`, `months_values`, `customer_guess`, `vat_guess`, `foerderung_mentioned`, `hybrid_mentioned`, `delivery_guess`, dazu `first_seen`, `rate_history`; `sources` = Seiten/Karten/Fehler je Quelle |
| `data/recently_gone.json` | in den letzten 7 Tagen gesehen, im letzten Lauf nicht mehr |
| `data/runs/<ts>.json` | Kurzbilanz je Lauf (letzte 120) |

Felder `*_guess` sind Heuristiken – maßgeblich ist `text`. Zeitstempel UTC ohne „Z“. Keine Gewähr, keine Detailseiten, robots.txt wird beachtet.
