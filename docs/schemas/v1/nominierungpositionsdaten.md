## NominierungPositionsdaten Type

`object` ([NominierungPositionsdaten](nominierungpositionsdaten.md))

# NominierungPositionsdaten Properties

| Property                                                            | Type      | Required | Nullable       | Defined by                                                                                                                                                                                                                                                               |
| :------------------------------------------------------------------ | :-------- | :------- | :------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [positionsnummer](#positionsnummer)                                 | `integer` | Optional | cannot be null | [NominierungPositionsdaten](nominierungpositionsdaten-properties-positionsnummer.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/NominierungPositionsdaten.schema.json#/properties/positionsnummer")                                 |
| [charakterisierungLieferposition](#charakterisierunglieferposition) | `array`   | Optional | can be null    | [NominierungPositionsdaten](nominierungpositionsdaten-properties-charakterisierunglieferposition.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/NominierungPositionsdaten.schema.json#/properties/charakterisierungLieferposition") |
| [kapazitaetsprodukt](#kapazitaetsprodukt)                           | `array`   | Optional | can be null    | [NominierungPositionsdaten](nominierungpositionsdaten-properties-kapazitaetsprodukt.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/NominierungPositionsdaten.schema.json#/properties/kapazitaetsprodukt")                           |
| [lokationsdaten](#lokationsdaten)                                   | `array`   | Optional | can be null    | [NominierungPositionsdaten](nominierungpositionsdaten-properties-lokationsdaten.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/NominierungPositionsdaten.schema.json#/properties/lokationsdaten")                                   |
| [identifikation](#identifikation)                                   | `array`   | Optional | can be null    | [NominierungPositionsdaten](nominierungpositionsdaten-properties-identifikation.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/NominierungPositionsdaten.schema.json#/properties/identifikation")                                   |

## positionsnummer

Positionsnummer

`positionsnummer`

*   is optional

*   Type: `integer`

*   cannot be null

*   defined in: [NominierungPositionsdaten](nominierungpositionsdaten-properties-positionsnummer.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/NominierungPositionsdaten.schema.json#/properties/positionsnummer")

### positionsnummer Type

`integer`

## charakterisierungLieferposition

Charakterisierungen der Lieferposition

`charakterisierungLieferposition`

*   is optional

*   Type: `string[]` ([CharakterisierungLieferposition](charakterisierunglieferposition.md))

*   can be null

*   defined in: [NominierungPositionsdaten](nominierungpositionsdaten-properties-charakterisierunglieferposition.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/NominierungPositionsdaten.schema.json#/properties/charakterisierungLieferposition")

### charakterisierungLieferposition Type

`string[]` ([CharakterisierungLieferposition](charakterisierunglieferposition.md))

## kapazitaetsprodukt

Kapazitätsprodukte

`kapazitaetsprodukt`

*   is optional

*   Type: `string[]` ([Kapazitaetsprodukt](kapazitaetsprodukt.md))

*   can be null

*   defined in: [NominierungPositionsdaten](nominierungpositionsdaten-properties-kapazitaetsprodukt.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/NominierungPositionsdaten.schema.json#/properties/kapazitaetsprodukt")

### kapazitaetsprodukt Type

`string[]` ([Kapazitaetsprodukt](kapazitaetsprodukt.md))

## lokationsdaten

Lokationsdaten der Position

`lokationsdaten`

*   is optional

*   Type: `object[]` ([NominierungLokationsdaten](nominierunglokationsdaten.md))

*   can be null

*   defined in: [NominierungPositionsdaten](nominierungpositionsdaten-properties-lokationsdaten.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/NominierungPositionsdaten.schema.json#/properties/lokationsdaten")

### lokationsdaten Type

`object[]` ([NominierungLokationsdaten](nominierunglokationsdaten.md))

## identifikation

Identifikationen der Beteiligten

`identifikation`

*   is optional

*   Type: `object[]` ([Identifikation](identifikation.md))

*   can be null

*   defined in: [NominierungPositionsdaten](nominierungpositionsdaten-properties-identifikation.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/NominierungPositionsdaten.schema.json#/properties/identifikation")

### identifikation Type

`object[]` ([Identifikation](identifikation.md))
