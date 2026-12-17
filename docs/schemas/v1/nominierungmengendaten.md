## NominierungMengendaten Type

`object` ([NominierungMengendaten](nominierungmengendaten.md))

# NominierungMengendaten Properties

| Property                            | Type     | Required | Nullable       | Defined by                                                                                                                                                                                                |
| :---------------------------------- | :------- | :------- | :------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [energierichtung](#energierichtung) | `string` | Optional | cannot be null | [NominierungMengendaten](energierichtung.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/Energierichtung.schema.json#/properties/energierichtung")                   |
| [wert](#wert)                       | `number` | Optional | cannot be null | [NominierungMengendaten](nominierungmengendaten-properties-wert.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/NominierungMengendaten.schema.json#/properties/wert") |
| [einheit](#einheit)                 | `string` | Optional | cannot be null | [NominierungMengendaten](mengeneinheit.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/Mengeneinheit.schema.json#/properties/einheit")                               |
| [kapazitaetsart](#kapazitaetsart)   | `string` | Optional | cannot be null | [NominierungMengendaten](kapazitaetsart.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/Kapazitaetsart.schema.json#/properties/kapazitaetsart")                      |

## energierichtung

Spezifiziert die Energierichtung einer Markt- und/oder Messlokation

`energierichtung`

*   is optional

*   Type: `string` ([Energierichtung](energierichtung.md))

*   cannot be null

*   defined in: [NominierungMengendaten](energierichtung.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/Energierichtung.schema.json#/properties/energierichtung")

### energierichtung Type

`string` ([Energierichtung](energierichtung.md))

### energierichtung Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value     | Explanation |
| :-------- | :---------- |
| `"AUSSP"` |             |
| `"EINSP"` |             |

## wert

Mengenwert

`wert`

*   is optional

*   Type: `number`

*   cannot be null

*   defined in: [NominierungMengendaten](nominierungmengendaten-properties-wert.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/NominierungMengendaten.schema.json#/properties/wert")

### wert Type

`number`

## einheit

Einheit: Messgrößen, die per Messung oder Vorgabe ermittelt werden können

`einheit`

*   is optional

*   Type: `string` ([Mengeneinheit](mengeneinheit.md))

*   cannot be null

*   defined in: [NominierungMengendaten](mengeneinheit.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/Mengeneinheit.schema.json#/properties/einheit")

### einheit Type

`string` ([Mengeneinheit](mengeneinheit.md))

### einheit Constraints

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

## kapazitaetsart

Art der Kapazität

`kapazitaetsart`

*   is optional

*   Type: `string` ([Kapazitaetsart](kapazitaetsart.md))

*   cannot be null

*   defined in: [NominierungMengendaten](kapazitaetsart.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/Kapazitaetsart.schema.json#/properties/kapazitaetsart")

### kapazitaetsart Type

`string` ([Kapazitaetsart](kapazitaetsart.md))

### kapazitaetsart Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value                                         | Explanation |
| :-------------------------------------------- | :---------- |
| `"UNTERBRECHBARE_KAPAZITAET"`                 |             |
| `"FESTE_KAPAZITAET_OHNE_DAY_AHEAD"`           |             |
| `"FESTE_DAY_AHEAD_KAPAZITAET"`                |             |
| `"UNTERE_GRENZE_RENOMINIERUNGSBESCHRAENKUNG"` |             |
| `"OBERE_GRENZE_RENOMINIERUNGSBESCHRAENKUNG"`  |             |
