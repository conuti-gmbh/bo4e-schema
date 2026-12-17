## BilanzierungsmengePositionsdaten Type

`object` ([BilanzierungsmengePositionsdaten](bilanzierungsmengepositionsdaten.md))

# BilanzierungsmengePositionsdaten Properties

| Property                                  | Type      | Required | Nullable       | Defined by                                                                                                                                                                                                                                                    |
| :---------------------------------------- | :-------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [positionsnummer](#positionsnummer)       | `integer` | Optional | cannot be null | [BilanzierungsmengePositionsdaten](bilanzierungsmengepositionsdaten-properties-positionsnummer.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/BilanzierungsmengePositionsdaten.schema.json#/properties/positionsnummer") |
| [gasqualitaet](#gasqualitaet)             | `string`  | Optional | cannot be null | [BilanzierungsmengePositionsdaten](gasqualitaet.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/Gasqualitaet.schema.json#/properties/gasqualitaet")                                                                      |
| [optimierungsanteil](#optimierungsanteil) | `object`  | Optional | cannot be null | [BilanzierungsmengePositionsdaten](optimierungsanteil.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/Optimierungsanteil.schema.json#/properties/optimierungsanteil")                                                     |
| [lokationsdaten](#lokationsdaten)         | `array`   | Optional | can be null    | [BilanzierungsmengePositionsdaten](bilanzierungsmengepositionsdaten-properties-lokationsdaten.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/BilanzierungsmengePositionsdaten.schema.json#/properties/lokationsdaten")   |
| [identifikation](#identifikation)         | `array`   | Optional | can be null    | [BilanzierungsmengePositionsdaten](bilanzierungsmengepositionsdaten-properties-identifikation.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/BilanzierungsmengePositionsdaten.schema.json#/properties/identifikation")   |

## positionsnummer

Positionsnummer

`positionsnummer`

*   is optional

*   Type: `integer`

*   cannot be null

*   defined in: [BilanzierungsmengePositionsdaten](bilanzierungsmengepositionsdaten-properties-positionsnummer.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/BilanzierungsmengePositionsdaten.schema.json#/properties/positionsnummer")

### positionsnummer Type

`integer`

## gasqualitaet

Unterscheidung für hoch- und niedrig-kalorisches Gas.

`gasqualitaet`

*   is optional

*   Type: `string` ([Gasqualitaet](gasqualitaet.md))

*   cannot be null

*   defined in: [BilanzierungsmengePositionsdaten](gasqualitaet.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/Gasqualitaet.schema.json#/properties/gasqualitaet")

### gasqualitaet Type

`string` ([Gasqualitaet](gasqualitaet.md))

### gasqualitaet Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value     | Explanation |
| :-------- | :---------- |
| `"H_GAS"` |             |
| `"L_GAS"` |             |

## optimierungsanteil

Optimierungsanteil

`optimierungsanteil`

*   is optional

*   Type: `object` ([Optimierungsanteil](optimierungsanteil.md))

*   cannot be null

*   defined in: [BilanzierungsmengePositionsdaten](optimierungsanteil.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/Optimierungsanteil.schema.json#/properties/optimierungsanteil")

### optimierungsanteil Type

`object` ([Optimierungsanteil](optimierungsanteil.md))

## lokationsdaten

Lokationsdaten der Position

`lokationsdaten`

*   is optional

*   Type: `object[]` ([BilanzierungsmengeLokationsdaten](bilanzierungsmengelokationsdaten.md))

*   can be null

*   defined in: [BilanzierungsmengePositionsdaten](bilanzierungsmengepositionsdaten-properties-lokationsdaten.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/BilanzierungsmengePositionsdaten.schema.json#/properties/lokationsdaten")

### lokationsdaten Type

`object[]` ([BilanzierungsmengeLokationsdaten](bilanzierungsmengelokationsdaten.md))

## identifikation

Identifikationen der Beteiligten

`identifikation`

*   is optional

*   Type: `object[]` ([Identifikation](identifikation.md))

*   can be null

*   defined in: [BilanzierungsmengePositionsdaten](bilanzierungsmengepositionsdaten-properties-identifikation.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/BilanzierungsmengePositionsdaten.schema.json#/properties/identifikation")

### identifikation Type

`object[]` ([Identifikation](identifikation.md))
