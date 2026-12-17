## Identifikation Type

`object` ([Identifikation](identifikation.md))

# Identifikation Properties

| Property                                | Type     | Required | Nullable       | Defined by                                                                                                                                                                            |
| :-------------------------------------- | :------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [artIdentifikation](#artidentifikation) | `string` | Optional | cannot be null | [Identifikation](artidentifikation.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/ArtIdentifikation.schema.json#/properties/artIdentifikation") |
| [code](#code)                           | `string` | Optional | cannot be null | [Identifikation](identifikation-properties-code.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/Identifikation.schema.json#/properties/code")     |
| [rollencodetyp](#rollencodetyp)         | `string` | Optional | cannot be null | [Identifikation](rollencodetyp.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/Rollencodetyp.schema.json#/properties/rollencodetyp")             |

## artIdentifikation

Art der Identifikation

`artIdentifikation`

*   is optional

*   Type: `string` ([ArtIdentifikation](artidentifikation.md))

*   cannot be null

*   defined in: [Identifikation](artidentifikation.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/ArtIdentifikation.schema.json#/properties/artIdentifikation")

### artIdentifikation Type

`string` ([ArtIdentifikation](artidentifikation.md))

### artIdentifikation Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value                       | Explanation |
| :-------------------------- | :---------- |
| `"VIRTUELLER_HANDELSPUNKT"` |             |
| `"BILANZKREIS_EXTERN"`      |             |
| `"NETZKONTO_VORGELAGERT"`   |             |
| `"BILANZKREIS"`             |             |
| `"HERKUNFTSBILANZKREIS"`    |             |
| `"ZIELBILANZKREIS"`         |             |
| `"BILANZKREIS_INTERN"`      |             |
| `"NETZKONTO"`               |             |
| `"NETZBETREIBER"`           |             |
| `"NETZKONTO_NACHGELAGERT"`  |             |

## code

Identifikationscode

`code`

*   is optional

*   Type: `string`

*   cannot be null

*   defined in: [Identifikation](identifikation-properties-code.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/Identifikation.schema.json#/properties/code")

### code Type

`string`

## rollencodetyp

Rollencodetyp

`rollencodetyp`

*   is optional

*   Type: `string` ([Rollencodetyp](rollencodetyp.md))

*   cannot be null

*   defined in: [Identifikation](rollencodetyp.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/Rollencodetyp.schema.json#/properties/rollencodetyp")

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
