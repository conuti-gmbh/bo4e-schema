## Preis Type

`object` ([Preis](preis.md))

# Preis Properties

| Property                        | Type      | Required | Nullable       | Defined by                                                                                                                                                               |
| :------------------------------ | :-------- | :------- | :------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [wert](#wert)                   | `number`  | Optional | cannot be null | [Preis](preis-properties-wert.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/Preis.schema.json#/properties/wert")                   |
| [menge](#menge)                 | `integer` | Optional | cannot be null | [Preis](preis-properties-menge.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/Preis.schema.json#/properties/menge")                 |
| [minimaleMenge](#minimalemenge) | `integer` | Optional | cannot be null | [Preis](preis-properties-minimalemenge.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/Preis.schema.json#/properties/minimaleMenge") |
| [maximaleMenge](#maximalemenge) | `integer` | Optional | cannot be null | [Preis](preis-properties-maximalemenge.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/Preis.schema.json#/properties/maximaleMenge") |
| [einheit](#einheit)             | `string`  | Optional | cannot be null | [Preis](waehrungseinheit.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/Waehrungseinheit.schema.json#/properties/einheit")         |
| [bezugswert](#bezugswert)       | `string`  | Optional | cannot be null | [Preis](mengeneinheit.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/Mengeneinheit.schema.json#/properties/bezugswert")            |
| [status](#status)               | `string`  | Optional | cannot be null | [Preis](preisstatus.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/Preisstatus.schema.json#/properties/status")                    |
| [preisart](#preisart)           | `string`  | Optional | cannot be null | [Preis](preisart.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/Preisart.schema.json#/properties/preisart")                        |

## wert

wert

`wert`

*   is optional

*   Type: `number`

*   cannot be null

*   defined in: [Preis](preis-properties-wert.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/Preis.schema.json#/properties/wert")

### wert Type

`number`

### wert Constraints

**unknown format**: the value of this string must follow the format: `float`

## menge

menge

`menge`

*   is optional

*   Type: `integer`

*   cannot be null

*   defined in: [Preis](preis-properties-menge.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/Preis.schema.json#/properties/menge")

### menge Type

`integer`

## minimaleMenge

minimale Menge

`minimaleMenge`

*   is optional

*   Type: `integer`

*   cannot be null

*   defined in: [Preis](preis-properties-minimalemenge.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/Preis.schema.json#/properties/minimaleMenge")

### minimaleMenge Type

`integer`

## maximaleMenge

maximale Menge

`maximaleMenge`

*   is optional

*   Type: `integer`

*   cannot be null

*   defined in: [Preis](preis-properties-maximalemenge.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/Preis.schema.json#/properties/maximaleMenge")

### maximaleMenge Type

`integer`

## einheit

Waehrungseinheit

`einheit`

*   is optional

*   Type: `string` ([Waehrungseinheit](waehrungseinheit.md))

*   cannot be null

*   defined in: [Preis](waehrungseinheit.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/Waehrungseinheit.schema.json#/properties/einheit")

### einheit Type

`string` ([Waehrungseinheit](waehrungseinheit.md))

### einheit Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value   | Explanation |
| :------ | :---------- |
| `"EUR"` |             |
| `"CT"`  |             |

## bezugswert

Einheit: Messgrößen, die per Messung oder Vorgabe ermittelt werden können

`bezugswert`

*   is optional

*   Type: `string` ([Mengeneinheit](mengeneinheit.md))

*   cannot be null

*   defined in: [Preis](mengeneinheit.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/Mengeneinheit.schema.json#/properties/bezugswert")

### bezugswert Type

`string` ([Mengeneinheit](mengeneinheit.md))

### bezugswert Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value                     | Explanation |
| :------------------------ | :---------- |
| `"W"`                     |             |
| `"WH"`                    |             |
| `"KW"`                    |             |
| `"KWH"`                   |             |
| `"KVARH"`                 |             |
| `"MW"`                    |             |
| `"MWH"`                   |             |
| `"STUECK"`                |             |
| `"KUBIKMETER"`            |             |
| `"STUNDE"`                |             |
| `"TAG"`                   |             |
| `"MONAT"`                 |             |
| `"JAHR"`                  |             |
| `"PROZENT"`               |             |
| `"ANZAHL"`                |             |
| `"VAR"`                   |             |
| `"KVAR"`                  |             |
| `"VARH"`                  |             |
| `"KWHK"`                  |             |
| `"Z16"`                   |             |
| `"KWT"`                   |             |
| `"WATT_PRO_QUADRATMETER"` |             |
| `"METER_PRO_SEKUNDE"`     |             |
| `"KWH_H"`                 |             |
| `"KWH_D"`                 |             |

## status

Preisstatus

`status`

*   is optional

*   Type: `string` ([Preisstatus](preisstatus.md))

*   cannot be null

*   defined in: [Preis](preisstatus.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/Preisstatus.schema.json#/properties/status")

### status Type

`string` ([Preisstatus](preisstatus.md))

### status Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value          | Explanation |
| :------------- | :---------- |
| `"VORLAEUFIG"` |             |
| `"ENDGUELTIG"` |             |

## preisart

Preisart Code

`preisart`

*   is optional

*   Type: `string` ([Preisart](preisart.md))

*   cannot be null

*   defined in: [Preis](preisart.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/Preisart.schema.json#/properties/preisart")

### preisart Type

`string` ([Preisart](preisart.md))

### preisart Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value                 | Explanation |
| :-------------------- | :---------- |
| `"EINRICHTUNGSPREIS"` |             |
| `"TRANSAKTIONSPREIS"` |             |
| `"BETRIEBSPREIS"`     |             |
