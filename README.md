# Digitale Visitenkarte – Ingenieurbüro Kaufmann

Ersatz für becard: statische Seite, ohne Abo, ohne Tracking, ohne Drittanbieter.

## Inhalt
- `index.html` – die Visitenkarte (Kontakt speichern, Teilen, QR-Code zeigen, Impressum)
- `christian-kaufmann.vcf` – Kontaktdatei (vCard 3.0, mit Logo als Kontaktbild)
- `qr-visitenkarte.svg` / `.png` – QR-Code für Druck (Visitenkarte, Flyer, Bauzaun, Mail-Signatur)
- `fonts/` – Nunito Sans lokal (DSGVO: kein Google-Fonts-Aufruf)
- `CNAME` – Subdomain für GitHub Pages

## Veröffentlichen (wie heizungstausch.ing-kaufmann.de)
1. Neues Repo unter ing-kaufmann anlegen, z. B. `visitenkarte`, alle Dateien hochladen.
2. Settings → Pages → Branch `main` / root.
3. Beim Domain-Anbieter: CNAME-Eintrag `kontakt` → `ing-kaufmann.github.io`.
4. In Pages „Enforce HTTPS“ aktivieren.

Der QR-Code zeigt auf **https://kontakt.ing-kaufmann.de/**. Ändert sich die Adresse, QR-Code neu erzeugen
(auch die URL in index.html: og:image und `var url`).

## Daten ändern
Telefon, Titel etc. in `index.html` UND in `christian-kaufmann.vcf` anpassen.
Der QR-Code bleibt gleich, solange die Adresse gleich bleibt – anders als bei becard nie mehr neu drucken.
