# Mein Kochbuch – JSON-Importformat (Version 1)

Gilt ab App-Version V1.3. Import in der App: **Rezepte → ⤓ Import** (Datei wählen oder JSON einfügen → Prüfen → Importieren).

## Grundregeln

- Eine Datei kann beliebig viele Rezepte enthalten.
- Vorhandene Rezepte werden **nie überschrieben**.
- **Dubletten** werden über die Quellen-URL erkannt (unabhängig von `www.`, `http/https`, abschließendem `/` und `utm_*`-Parametern). Ohne URL wird über den Titel verglichen.
- Jedes importierte Rezept bekommt eine **eigene interne ID**. Eine mitgelieferte `id` wird als externe ID gespeichert.
- Status nach dem Import immer: **„Noch nicht ausprobiert“**. Bewertungen werden ausschließlich in der App erfasst und sind fest mit dem Rezept verknüpft.
- Rezepte **ohne** `"verification": {"verified": true}` werden in der Vorschau angezeigt, sind aber **standardmäßig abgewählt**.
- Ein Import lässt sich unter „Letzte Importe“ rückgängig machen. Bereits gekochte oder bewertete Rezepte bleiben dabei erhalten.
- Originalmengen bitte unverändert übernehmen. Die App rechnet nur in der Anzeige auf andere Portionszahlen um.

## Aufbau

```json
{
  "format": "mein-kochbuch-rezepte",
  "version": 1,
  "recipes": [ { …Rezept… }, { …Rezept… } ]
}
```

## Felder eines Rezepts

| Feld | Pflicht | Typ | Beschreibung |
|---|---|---|---|
| `id` | empfohlen | Text | Eigene ID, z. B. `"kb-003"`. Wird als externe ID gespeichert. |
| `title` | **ja** | Text | Rezeptname wie im Original |
| `source.name` | **ja** | Text | z. B. `"Maras Wunderland"`, `"Chefkoch"` |
| `source.url` | **ja** | Text | Direkter Link zum Originalrezept (https://…) |
| `verification.verified` | **ja** | true/false | `true` = Originalrezept existiert und die Angaben wurden geprüft |
| `verification.checkedAt` | empfohlen | Datum | `"2026-12-08"` |
| `verification.rating` | optional | Zahl | Durchschnittsbewertung an der Quelle, z. B. `4.6` |
| `verification.ratingCount` | optional | Zahl | Anzahl Bewertungen an der Quelle |
| `verification.note` | optional | Text | z. B. `"Redaktionell getestet (LECKER-Testküche)"` |
| `category` | empfohlen | Text | z. B. `"Vegetarisch"`, `"Fleisch"`, `"Fisch"`, `"Asiatisch"` |
| `emoji` | optional | Text | Symbol. Fehlt es, wählt die App eines passend zur Kategorie. |
| `servings` | **ja** | Zahl | Portionen laut Original |
| `prepTime` | **ja** | Zahl | Vorbereitungszeit in Minuten |
| `cookTime` | **ja** | Zahl | Koch- bzw. Backzeit in Minuten |
| `totalTime` | optional | Zahl | Gesamtzeit in Minuten (sonst Vorbereitung + Kochzeit) |
| `nutrition` | optional | Objekt | **Pro Portion**: `kcal`, `protein`, `carbs`, `fat`, `fiber` (Gramm) |
| `nutritionSource` | optional | Text | `"laut Quelle"` oder `"berechnet"` |
| `tags` | optional | Liste | z. B. `["Feierabend", "eiweißreich"]` |
| `ingredients` | **ja** | Liste | siehe unten |
| `steps` | **ja** | Liste | siehe unten |
| `notes` | optional | Text | Tipps aus dem Original |

### Zutaten (`ingredients`)

```json
{ "name": "Hähnchenbrustfilet", "amount": 400, "unit": "g", "note": "in Streifen" }
```

- `amount`: Zahl (`400`, `0.5`) oder Text für Bereiche/Brüche (`"1-2"`, `"½"`). `null`, wenn keine Menge angegeben ist („nach Geschmack“).
- `unit`: z. B. `g`, `kg`, `ml`, `l`, `EL`, `TL`, `Prise`, `Stück`, `Dose`, `Packung`, `Bund`, `Zehe`, `Becher`, `Handvoll`. Leer lassen bei Stückangaben ohne Einheit („2 Zwiebeln“).
- `note`: Zusatz wie „fein gewürfelt“, „abgetropft“, „nach Geschmack“.
- `optional: true` markiert optionale Zutaten.
- Alternativ ist eine Textzeile erlaubt (`"500 g Rinderhackfleisch"`). Die App zerlegt sie selbst, das strukturierte Objekt ist aber genauer.

### Zubereitung (`steps`)

```json
{ "text": "Hähnchen in einer Pfanne goldbraun anbraten.", "minutes": 6 }
```

`minutes` ist optional. Reine Textzeilen sind ebenfalls erlaubt.

## Vollständiges Beispiel

Siehe `import-vorlage.json`. Die Quelle darin ist ein Platzhalter (example.com) und kein echtes Rezept.

## Ebenfalls akzeptiert

- Eine reine Liste `[ {…}, {…} ]` ohne Hülle.
- schema.org-`Recipe`-Daten (JSON-LD, wie sie viele Rezeptseiten eingebettet haben): `name`, `recipeIngredient`, `recipeInstructions`, `recipeYield`, `prepTime`/`cookTime` als `PT15M`, `nutrition.calories` usw. Dort fehlt `verification`, deshalb sind solche Rezepte in der Vorschau abgewählt.
