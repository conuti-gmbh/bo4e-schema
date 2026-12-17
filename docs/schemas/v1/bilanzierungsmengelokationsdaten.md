## BilanzierungsmengeLokationsdaten Type

`object` ([BilanzierungsmengeLokationsdaten](bilanzierungsmengelokationsdaten.md))

# BilanzierungsmengeLokationsdaten Properties

| Property                        | Type     | Required | Nullable       | Defined by                                                                                                                                                                                                                                            |
| :------------------------------ | :------- | :------- | :------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [lokationsId](#lokationsid)     | `string` | Optional | cannot be null | [BilanzierungsmengeLokationsdaten](bilanzierungsmengelokationsdaten-properties-lokationsid.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/BilanzierungsmengeLokationsdaten.schema.json#/properties/lokationsId") |
| [lokationsTyp](#lokationstyp)   | `string` | Optional | cannot be null | [BilanzierungsmengeLokationsdaten](lokationstyp.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/Lokationstyp.schema.json#/properties/lokationsTyp")                                                              |
| [rollencodetyp](#rollencodetyp) | `string` | Optional | cannot be null | [BilanzierungsmengeLokationsdaten](rollencodetyp.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/Rollencodetyp.schema.json#/properties/rollencodetyp")                                                           |
| [startdatum](#startdatum)       | `string` | Optional | cannot be null | [BilanzierungsmengeLokationsdaten](bilanzierungsmengelokationsdaten-properties-startdatum.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/BilanzierungsmengeLokationsdaten.schema.json#/properties/startdatum")   |
| [enddatum](#enddatum)           | `string` | Optional | cannot be null | [BilanzierungsmengeLokationsdaten](bilanzierungsmengelokationsdaten-properties-enddatum.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/BilanzierungsmengeLokationsdaten.schema.json#/properties/enddatum")       |
| [mengendaten](#mengendaten)     | `array`  | Optional | can be null    | [BilanzierungsmengeLokationsdaten](bilanzierungsmengelokationsdaten-properties-mengendaten.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/BilanzierungsmengeLokationsdaten.schema.json#/properties/mengendaten") |

## lokationsId

ID der Lokation

`lokationsId`

*   is optional

*   Type: `string`

*   cannot be null

*   defined in: [BilanzierungsmengeLokationsdaten](bilanzierungsmengelokationsdaten-properties-lokationsid.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/BilanzierungsmengeLokationsdaten.schema.json#/properties/lokationsId")

### lokationsId Type

`string`

## lokationsTyp

Gibt an, ob es sich um eine Markt- oder Messlokation handelt

`lokationsTyp`

*   is optional

*   Type: `string` ([Lokationstyp](lokationstyp.md))

*   cannot be null

*   defined in: [BilanzierungsmengeLokationsdaten](lokationstyp.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/Lokationstyp.schema.json#/properties/lokationsTyp")

### lokationsTyp Type

`string` ([Lokationstyp](lokationstyp.md))

### lokationsTyp Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value                    | Explanation |
| :----------------------- | :---------- |
| `"MALO"`                 |             |
| `"MELO"`                 |             |
| `"NELO"`                 |             |
| `"TECHNISCHE_RESSOURCE"` |             |
| `"STEUERBARE_RESSOURCE"` |             |
| `"TRANCHE"`              |             |
| `"MABIS_ZAEHLPUNKT"`     |             |
| `"MARKTGEBIET"`          |             |
| `"NKP"`                  |             |

## rollencodetyp

Rollencodetyp

`rollencodetyp`

*   is optional

*   Type: `string` ([Rollencodetyp](rollencodetyp.md))

*   cannot be null

*   defined in: [BilanzierungsmengeLokationsdaten](rollencodetyp.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/Rollencodetyp.schema.json#/properties/rollencodetyp")

### rollencodetyp Type

`string` ([Rollencodetyp](rollencodetyp.md))

### rollencodetyp Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value    | Explanation |
| :------- | :---------- |
| `"BDEW"` |             |
| `"GS1"`  |             |
| `"GLN"`  |             |
| `"DVGW"` |             |

## startdatum

Beginn des Gültigkeitszeitraums der Lokationsdaten

`startdatum`

*   is optional

*   Type: `string`

*   cannot be null

*   defined in: [BilanzierungsmengeLokationsdaten](bilanzierungsmengelokationsdaten-properties-startdatum.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/BilanzierungsmengeLokationsdaten.schema.json#/properties/startdatum")

### startdatum Type

`string`

### startdatum Constraints

**date time**: the string must be a date time string, according to [RFC 3339, section 5.6](https://tools.ietf.org/html/rfc3339 "check the specification")

## enddatum

Ende des Gültigkeitszeitraums der Lokationsdaten

`enddatum`

*   is optional

*   Type: `string`

*   cannot be null

*   defined in: [BilanzierungsmengeLokationsdaten](bilanzierungsmengelokationsdaten-properties-enddatum.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/BilanzierungsmengeLokationsdaten.schema.json#/properties/enddatum")

### enddatum Type

`string`

### enddatum Constraints

**date time**: the string must be a date time string, according to [RFC 3339, section 5.6](https://tools.ietf.org/html/rfc3339 "check the specification")

## mengendaten

Mengendaten der Lokation

`mengendaten`

*   is optional

*   Type: `object[]` ([BilanzierungsmengeMengendaten](bilanzierungsmengemengendaten.md))

*   can be null

*   defined in: [BilanzierungsmengeLokationsdaten](bilanzierungsmengelokationsdaten-properties-mengendaten.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/BilanzierungsmengeLokationsdaten.schema.json#/properties/mengendaten")

### mengendaten Type

`object[]` ([BilanzierungsmengeMengendaten](bilanzierungsmengemengendaten.md))
