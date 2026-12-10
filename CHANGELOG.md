# Änderungen

## v0.3.1 (unveröffentlicht)

- **Behoben:** `serde` 1.0.230 statt 1.0.229, die auf crates.io zurückgezogen wurde (yanked); `cargo deny` schlug
  deshalb fehl. Rust-SDK `v0.3.1`.
- **Rust ab 1.88** statt 1.87 (wie das SDK). Mit älteren Versionen als der festgelegten Toolchain baute schon v0.3.0
  nicht: Die Art `phone` brauchte eine Typableitung, die erst neuere Compiler können; jetzt mit ausdrücklichem Typ,
  dieselben Daten. Die CI prüft die Mindestversion und baut mit `--locked`.

## v0.3.0 (unveröffentlicht)

- **Dateinamen nach ADR 0032 von Runnel:** Die Beschreibung des Plugins heißt `faker.plugin.yaml` (ohne Feld `name`)
  und verlangt `requires: ">=1.0"`; das Archiv enthält `faker/faker.plugin.yaml`. Ältere Runnel-Versionen erkennen
  das Plugin nicht mehr. Beispiele ohne `name`, Aufrufe von Pipelines über den Namen (`pipeline: people`).
- Rust-SDK `v0.3.0`; `serde_json` 1.0.157 (RUSTSEC-2026-0649, RUSTSEC-2026-0650, RUSTSEC-2026-0659).

## v0.2.0 (unveröffentlicht)

- Referenz für `faker.rows`, `faker.fill` und `faker.value` (ADR 0014 von Runnel, E15b): gesetzte Felder bzw.
  Ergebnis, weitergegebene Datensätze, Fehler und Grenzen. Runnel zeigt sie in der Hilfe des Editors; ein Test prüft
  sie mit `check_references` des SDK.
- Rust-SDK `v0.2.0`.

## v0.1.0 (2026-11-25)

- Arten `company`, `iban` (Land wählbar, gültige Prüfziffer), `bic`, `vatId` (DE, AT, GB mit Prüfziffer), `lorem`
  (Wörter oder Sätze); `nullRate` für alle Arten.
- Action `faker.value` für einen einzelnen Wert.
- Rust-SDK `v0.1.0` per Git-Tag statt `../sdk-rust`.
- Release-Archive für Windows und Linux mit `THIRD_PARTY_NOTICES` und `SHA256SUMS` (Workflow `release.yml`).
- `faker.rows`: Datensätze mit Personen, Adressen, Kontakten, Zahlen, Datumswerten, `pick` und `pattern`, Locales
  `de` und `en`, reproduzierbar mit `seed`, Prüfung mit `transform.init`, höchstens 10.000.000 Datensätze.
- `faker.fill`: setzt oder ersetzt Felder eingehender Datensätze; `consistent: true` ergibt für denselben Wert
  (mit Feld und `seed`) denselben Ersatz, zum Pseudonymisieren über Tabellen hinweg.
- Befund zu `de_de` in fake-rs 5.1.0 und eigene Listen für deutsche Vornamen, Straßen, Städte mit Postleitzahlen und
  Telefonnummern (README).
