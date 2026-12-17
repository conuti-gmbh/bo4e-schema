## Optimierungsanteil Type

`object` ([Optimierungsanteil](optimierungsanteil.md))

# Optimierungsanteil Properties

| Property                                        | Type     | Required | Nullable       | Defined by                                                                                                                                                                                                  |
| :---------------------------------------------- | :------- | :------- | :------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [artOptimierungsanteil](#artoptimierungsanteil) | `string` | Optional | cannot be null | [Optimierungsanteil](artoptimierungsanteil.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/ArtOptimierungsanteil.schema.json#/properties/artOptimierungsanteil")       |
| [prozentsatz](#prozentsatz)                     | `number` | Optional | cannot be null | [Optimierungsanteil](optimierungsanteil-properties-prozentsatz.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/Optimierungsanteil.schema.json#/properties/prozentsatz") |

## artOptimierungsanteil

Art des Optimierungsanteils

`artOptimierungsanteil`

*   is optional

*   Type: `string` ([ArtOptimierungsanteil](artoptimierungsanteil.md))

*   cannot be null

*   defined in: [Optimierungsanteil](artoptimierungsanteil.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/ArtOptimierungsanteil.schema.json#/properties/artOptimierungsanteil")

### artOptimierungsanteil Type

`string` ([ArtOptimierungsanteil](artoptimierungsanteil.md))

### artOptimierungsanteil Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value                             | Explanation |
| :-------------------------------- | :---------- |
| `"OPTIMIERUNGSANTEIL_WOCHENTAG"`  |             |
| `"OPTIMIERUNGSANTEIL_TEMPERATUR"` |             |
| `"OPTIMIERUNGSANTEIL_SONSTIGES"`  |             |

## prozentsatz

Prozentsatz des Optimierungsanteils

`prozentsatz`

*   is optional

*   Type: `number`

*   cannot be null

*   defined in: [Optimierungsanteil](optimierungsanteil-properties-prozentsatz.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/Optimierungsanteil.schema.json#/properties/prozentsatz")

### prozentsatz Type

`number`
