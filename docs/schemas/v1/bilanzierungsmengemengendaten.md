## BilanzierungsmengeMengendaten Type

`object` ([BilanzierungsmengeMengendaten](bilanzierungsmengemengendaten.md))

# BilanzierungsmengeMengendaten Properties

| Property                                      | Type      | Required | Nullable       | Defined by                                                                                                                                                                                                                                 |
| :-------------------------------------------- | :-------- | :------- | :------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [energierichtung](#energierichtung)           | `string`  | Optional | cannot be null | [BilanzierungsmengeMengendaten](energierichtung.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/Energierichtung.schema.json#/properties/energierichtung")                                             |
| [mengenspezifikation](#mengenspezifikation)   | `string`  | Optional | cannot be null | [BilanzierungsmengeMengendaten](mengenspezifikation.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/Mengenspezifikation.schema.json#/properties/mengenspezifikation")                                 |
| [wert](#wert)                                 | `number`  | Optional | cannot be null | [BilanzierungsmengeMengendaten](bilanzierungsmengemengendaten-properties-wert.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/BilanzierungsmengeMengendaten.schema.json#/properties/wert")             |
| [einheit](#einheit)                           | `string`  | Optional | cannot be null | [BilanzierungsmengeMengendaten](mengeneinheit.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/Mengeneinheit.schema.json#/properties/einheit")                                                         |
| [zeitreihentyp](#zeitreihentyp)               | `string`  | Optional | cannot be null | [BilanzierungsmengeMengendaten](zeitreihentyp.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/Zeitreihentyp.schema.json#/properties/zeitreihentyp")                                                   |
| [messwertstatus](#messwertstatus)             | `string`  | Optional | cannot be null | [BilanzierungsmengeMengendaten](messwertstatus.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/Messwertstatus.schema.json#/properties/messwertstatus")                                                |
| [tagesband](#tagesband)                       | `boolean` | Optional | cannot be null | [BilanzierungsmengeMengendaten](bilanzierungsmengemengendaten-properties-tagesband.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/BilanzierungsmengeMengendaten.schema.json#/properties/tagesband")   |
| [bilanzierungsmethode](#bilanzierungsmethode) | `string`  | Optional | cannot be null | [BilanzierungsmengeMengendaten](bilanzierungsmethode.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/Bilanzierungsmethode.schema.json#/properties/bilanzierungsmethode")                              |
| [startdatum](#startdatum)                     | `string`  | Optional | cannot be null | [BilanzierungsmengeMengendaten](bilanzierungsmengemengendaten-properties-startdatum.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/BilanzierungsmengeMengendaten.schema.json#/properties/startdatum") |
| [enddatum](#enddatum)                         | `string`  | Optional | cannot be null | [BilanzierungsmengeMengendaten](bilanzierungsmengemengendaten-properties-enddatum.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/BilanzierungsmengeMengendaten.schema.json#/properties/enddatum")     |

## energierichtung

Spezifiziert die Energierichtung einer Markt- und/oder Messlokation

`energierichtung`

*   is optional

*   Type: `string` ([Energierichtung](energierichtung.md))

*   cannot be null

*   defined in: [BilanzierungsmengeMengendaten](energierichtung.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/Energierichtung.schema.json#/properties/energierichtung")

### energierichtung Type

`string` ([Energierichtung](energierichtung.md))

### energierichtung Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value     | Explanation |
| :-------- | :---------- |
| `"AUSSP"` |             |
| `"EINSP"` |             |

## mengenspezifikation

Spezifikation der Menge

`mengenspezifikation`

*   is optional

*   Type: `string` ([Mengenspezifikation](mengenspezifikation.md))

*   cannot be null

*   defined in: [BilanzierungsmengeMengendaten](mengenspezifikation.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/Mengenspezifikation.schema.json#/properties/mengenspezifikation")

### mengenspezifikation Type

`string` ([Mengenspezifikation](mengenspezifikation.md))

### mengenspezifikation Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value                                         | Explanation |
| :-------------------------------------------- | :---------- |
| `"SLP_RESTLAST_VORVORTAG"`                    |             |
| `"SLP_ALLOKATION_SUMME"`                      |             |
| `"SLP_BASISMENGE_SYNTHETISCH_SUMME"`          |             |
| `"BK_TOLERANZ_UEBERTRAGEN"`                   |             |
| `"BK_TOLERANZ"`                               |             |
| `"BK_TOLERANZ_INKL_UBK"`                      |             |
| `"MEHRMENGE"`                                 |             |
| `"BK_SALDO_UEBERTRAGEN"`                      |             |
| `"MINDERMENGE"`                               |             |
| `"BK_BRENNWERTDIFFERENZ_RLM_UEBERTRAGEN"`     |             |
| `"BK_UMLAGEMENGE_SLP_UEBERTRAGEN"`            |             |
| `"BK_UMLAGEMENGE_RLM_UEBERTRAGEN"`            |             |
| `"BK_UMLAGEMENGE_KONVERTIERUNG_UEBERTRAGEN"`  |             |
| `"BK_SALDO_ABRECHNUNGSBRENNWERT_UEBERTRAGEN"` |             |
| `"BK_STUNDENSALDO_KUMULIERT_UEBERTRAGEN"`     |             |
| `"BK_FLEX_UEBERSCHREITUNG_UEBERTRAGEN"`       |             |
| `"BK_UMLAGEMENGE_SPEICHER_UEBERTRAGEN"`       |             |
| `"BK_SALDO"`                                  |             |
| `"BK_SALDO_INKL_UBK"`                         |             |
| `"BK_TOLERANZUEBERSCHREITUNG"`                |             |
| `"BK_TOLERANZUEBERSCHREITUNG_INKL_UBK"`       |             |
| `"BIO_FLEXIBILITAET"`                         |             |
| `"BK_SALDO_ABRECHNUNGSBRENNWERT"`             |             |
| `"BK_SALDO_ABRECHNUNGSBRENNWERT_INKL_UBK"`    |             |
| `"BK_UMLAGEMENGE_KONVERTIERUNG_INKL_UBK"`     |             |
| `"BK_KONVERTIERUNG_H_L"`                      |             |
| `"BK_KONVERTIERUNG_L_H"`                      |             |
| `"NK_SALDO"`                                  |             |
| `"BIO_SALDO_ENDGUELTIG"`                      |             |
| `"BIO_FLEXIBILITAET_MAX"`                     |             |
| `"BIO_FLEXIBILITAET_SALDO"`                   |             |
| `"BIO_SALDOVORTRAG"`                          |             |
| `"BIO_KONVERTIERUNG_H_L"`                     |             |
| `"BIO_KONVERTIERUNG_L_H"`                     |             |
| `"BK_BRENNWERTDIFFERENZ_RLM"`                 |             |
| `"BK_BRENNWERTDIFFERENZ_RLM_INKL_UBK"`        |             |
| `"NK_SALDO_ABRECHNUNGSBRENNWERT"`             |             |
| `"BK_STUNDENSALDO_KUMULIERT"`                 |             |
| `"BK_STUNDENSALDO_KUMULIERT_INKL_UBK"`        |             |
| `"BK_FLEX_UEBERSCHREITUNG"`                   |             |
| `"BK_FLEX_UEBERSCHREITUNG_INKL_UBK"`          |             |
| `"BK_UMLAGEMENGE_SLP_INKL_UBK"`               |             |
| `"BK_UMLAGEMENGE_RLM_INKL_UBK"`               |             |
| `"BK_SALDO_H_GAS_UEBERTRAGEN"`                |             |
| `"BK_SALDO_L_GAS_UEBERTRAGEN"`                |             |
| `"BK_UMLAGEMENGE_SPEICHER_INKL_UBK"`          |             |

## wert

Mengenwert

`wert`

*   is optional

*   Type: `number`

*   cannot be null

*   defined in: [BilanzierungsmengeMengendaten](bilanzierungsmengemengendaten-properties-wert.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/BilanzierungsmengeMengendaten.schema.json#/properties/wert")

### wert Type

`number`

## einheit

Einheit: Messgrößen, die per Messung oder Vorgabe ermittelt werden können

`einheit`

*   is optional

*   Type: `string` ([Mengeneinheit](mengeneinheit.md))

*   cannot be null

*   defined in: [BilanzierungsmengeMengendaten](mengeneinheit.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/Mengeneinheit.schema.json#/properties/einheit")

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

## zeitreihentyp

Zeitreihentyp

`zeitreihentyp`

*   is optional

*   Type: `string` ([Zeitreihentyp](zeitreihentyp.md))

*   cannot be null

*   defined in: [BilanzierungsmengeMengendaten](zeitreihentyp.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/Zeitreihentyp.schema.json#/properties/zeitreihentyp")

### zeitreihentyp Type

`string` ([Zeitreihentyp](zeitreihentyp.md))

### zeitreihentyp Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value                                                                                   | Explanation |
| :-------------------------------------------------------------------------------------- | :---------- |
| `"EGS"`                                                                                 |             |
| `"LGS"`                                                                                 |             |
| `"NZR"`                                                                                 |             |
| `"SES"`                                                                                 |             |
| `"SLS"`                                                                                 |             |
| `"TES"`                                                                                 |             |
| `"TLS"`                                                                                 |             |
| `"SLS_TLS"`                                                                             |             |
| `"SES_TES"`                                                                             |             |
| `"AUS"`                                                                                 |             |
| `"BAS"`                                                                                 |             |
| `"DBA"`                                                                                 |             |
| `"DZR"`                                                                                 |             |
| `"FPE"`                                                                                 |             |
| `"FPI"`                                                                                 |             |
| `"SRE"`                                                                                 |             |
| `"SRI"`                                                                                 |             |
| `"VZR"`                                                                                 |             |
| `"BIL"`                                                                                 |             |
| `"BIP"`                                                                                 |             |
| `"BIT"`                                                                                 |             |
| `"GAL"`                                                                                 |             |
| `"GAP"`                                                                                 |             |
| `"GAT"`                                                                                 |             |
| `"GEL"`                                                                                 |             |
| `"GEP"`                                                                                 |             |
| `"GET"`                                                                                 |             |
| `"SOL"`                                                                                 |             |
| `"SOP"`                                                                                 |             |
| `"SOT"`                                                                                 |             |
| `"WFL"`                                                                                 |             |
| `"WFP"`                                                                                 |             |
| `"WNL"`                                                                                 |             |
| `"WNP"`                                                                                 |             |
| `"WNT"`                                                                                 |             |
| `"WAL"`                                                                                 |             |
| `"WAP"`                                                                                 |             |
| `"WAT"`                                                                                 |             |
| `"AU1"`                                                                                 |             |
| `"BI1"`                                                                                 |             |
| `"BI2"`                                                                                 |             |
| `"BI3"`                                                                                 |             |
| `"GAA"`                                                                                 |             |
| `"GAB"`                                                                                 |             |
| `"GAC"`                                                                                 |             |
| `"GE1"`                                                                                 |             |
| `"GE2"`                                                                                 |             |
| `"GE3"`                                                                                 |             |
| `"SO1"`                                                                                 |             |
| `"SO2"`                                                                                 |             |
| `"SO3"`                                                                                 |             |
| `"WF1"`                                                                                 |             |
| `"WF2"`                                                                                 |             |
| `"WF3"`                                                                                 |             |
| `"WN1"`                                                                                 |             |
| `"WN2"`                                                                                 |             |
| `"WN3"`                                                                                 |             |
| `"WAA"`                                                                                 |             |
| `"WAB"`                                                                                 |             |
| `"WAC"`                                                                                 |             |
| `"AUSFALLARBEITSSUMME"`                                                                 |             |
| `"BILANZKREISABWEICHUNGSSALDO"`                                                         |             |
| `"DIFFERENZZEITREIHE"`                                                                  |             |
| `"DELTAZEITREIHE"`                                                                      |             |
| `"DELTAZEITREIHENUEBERTRAG"`                                                            |             |
| `"FAHRPLANENTNAHMESUMME"`                                                               |             |
| `"FAHRPLANEINSPEISESUMME"`                                                              |             |
| `"UEBERFUEHRUNGSZEITREIHE_SEKUNDAERREGELLEISTUNG_EXPORT"`                               |             |
| `"UEBERFUEHRUNGSZEITREIHE_SEKUNDAERREGELLEISTUNG_IMPORT"`                               |             |
| `"VERLUSTZEITREIHE"`                                                                    |             |
| `"EE_EINSPEISESUMME_BIOMASSE_BIOGAS_GEMESSEN"`                                          |             |
| `"EE_EINSPEISESUMME_BIOMASSE_BIOGAS_EINSPEISEPROFIL"`                                   |             |
| `"EE_EINSPEISESUMME_BIOMASSE_BIOGAS_TAGESPARAMETERABHAENGIGES_EINSPEISEPROFIL"`         |             |
| `"EE_EINSPEISESUMME_DEPONIE_KLAER_GRUBENGAS_GEMESSEN"`                                  |             |
| `"EE_EINSPEISESUMME_DEPONIE_KLAER_GRUBENGAS_EINSPEISEPROFIL"`                           |             |
| `"EE_EINSPEISESUMME_DEPONIE_KLAER_GRUBENGAS_TAGESPARAMETERABHAENGIGES_EINSPEISEPROFIL"` |             |
| `"EE_EINSPEISESUMME_GEOTHERMIE_GEMESSEN"`                                               |             |
| `"EE_EINSPEISESUMME_GEOTHERMIE_EINSPEISEPROFIL"`                                        |             |
| `"EE_EINSPEISESUMME_GEOTHERMIE_TAGESPARAMETERABHAENGIGES_EINSPEISEPROFIL"`              |             |
| `"EE_EINSPEISESUMME_SOLAR_GEMESSEN"`                                                    |             |
| `"EE_EINSPEISESUMME_SOLAR_EINSPEISEPROFIL"`                                             |             |
| `"EE_EINSPEISESUMME_SOLAR_TAGESPARAMETERABHAENGIGES_EINSPEISEPROFIL"`                   |             |
| `"EE_EINSPEISESUMME_WIND_OFFSHORE_GEMESSEN"`                                            |             |
| `"EE_EINSPEISESUMME_WIND_OFFSHORE_EINSPEISEPROFIL"`                                     |             |
| `"EE_EINSPEISESUMME_WIND_OFFSHORE_TAGESPARAMETERABHAENGIGES_EINSPEISEPROFIL"`           |             |
| `"EE_EINSPEISESUMME_WIND_ONSHORE_GEMESSEN"`                                             |             |
| `"EE_EINSPEISESUMME_WIND_ONSHORE_EINSPEISEPROFIL"`                                      |             |
| `"EE_EINSPEISESUMME_WIND_ONSHORE_TAGESPARAMETERABHAENGIGES_EINSPEISEPROFIL"`            |             |
| `"EE_EINSPEISESUMME_WASSERKRAFT_GEMESSEN"`                                              |             |
| `"EE_EINSPEISESUMME_WASSERKRAFT_EINSPEISEPROFIL"`                                       |             |
| `"EE_EINSPEISESUMME_WASSERKRAFT_TAGESPARAMETERABHAENGIGES_EINSPEISEPROFIL"`             |             |
| `"EEG_UEBERFUEHRUNG_AUSFALLARBEIT"`                                                     |             |
| `"EEG_UEBERFUEHRUNG_BIOMASSE_BIOGAS_WERTE"`                                             |             |
| `"EEG_UEBERFUEHRUNG_BIOMASSE_BIOGAS_STANDARDEINSPEISEPROFIL"`                           |             |
| `"EEG_UEBERFUEHRUNG_BIOMASSE_BIOGAS_TAGESPARAMETERABHAENGIGES_EINSPEISEPROFIL"`         |             |
| `"EEG_UEBERFUEHRUNG_DEPONIE_KLAER_GRUBENGAS_WERTE"`                                     |             |
| `"EEG_UEBERFUEHRUNG_DEPONIE_KLAER_GRUBENGAS_STANDARDEINSPEISEPROFIL"`                   |             |
| `"EEG_UEBERFUEHRUNG_DEPONIE_KLAER_GRUBENGAS_TAGESPARAMETERABHAENGIGES_EINSPEISEPROFIL"` |             |
| `"EEG_UEBERFUEHRUNG_GEOTHERMIE_WERTE"`                                                  |             |
| `"EEG_UEBERFUEHRUNG_GEOTHERMIE_STANDARDEINSPEISEPROFIL"`                                |             |
| `"EEG_UEBERFUEHRUNG_GEOTHERMIE_TAGESPARAMETERABHAENGIGES_EINSPEISEPROFIL"`              |             |
| `"EEG_UEBERFUEHRUNG_SOLAR_WERTE"`                                                       |             |
| `"EEG_UEBERFUEHRUNG_SOLAR_STANDARDEINSPEISEPROFIL"`                                     |             |
| `"EEG_UEBERFUEHRUNG_SOLAR_TAGESPARAMETERABHAENGIGES_EINSPEISEPROFIL"`                   |             |
| `"EEG_UEBERFUEHRUNG_WIND_OFFSHORE_WERTE"`                                               |             |
| `"EEG_UEBERFUEHRUNG_WIND_OFFSHORE_STANDARDEINSPEISEPROFIL"`                             |             |
| `"EEG_UEBERFUEHRUNG_WIND_OFFSHORE_TAGESPARAMETERABHAENGIGES_EINSPEISEPROFIL"`           |             |
| `"EEG_UEBERFUEHRUNG_WIND_ONSHORE_WERTE"`                                                |             |
| `"EEG_UEBERFUEHRUNG_WIND_ONSHORE_STANDARDEINSPEISEPROFIL"`                              |             |
| `"EEG_UEBERFUEHRUNG_WIND_ONSHORE_TAGESPARAMETERABHAENGIGES_EINSPEISEPROFIL"`            |             |
| `"EEG_UEBERFUEHRUNG_WASSERKRAFT_WERTE"`                                                 |             |
| `"EEG_UEBERFUEHRUNG_WASSERKRAFT_STANDARDEINSPEISEPROFIL"`                               |             |
| `"EEG_UEBERFUEHRUNG_WASSERKRAFT_TAGESPARAMETERABHAENGIGES_EINSPEISEPROFIL"`             |             |
| `"SLPSYN"`                                                                              |             |
| `"RLMMT"`                                                                               |             |
| `"SLPANA"`                                                                              |             |
| `"SONSTIGE_ENTRYSO_EXITSO"`                                                             |             |
| `"RLMNEV"`                                                                              |             |
| `"RLMOT"`                                                                               |             |
| `"FLUESSIGGASEINSPEISUNG"`                                                              |             |
| `"NETZKOPPLUNGSPUNKT"`                                                                  |             |
| `"ENTRY_BIOGAS"`                                                                        |             |
| `"ENTRYSP_EXITSP"`                                                                      |             |
| `"ENTRY_WASSERSTOFF"`                                                                   |             |

## messwertstatus

Der Status eines Zählerstandes

`messwertstatus`

*   is optional

*   Type: `string` ([Messwertstatus](messwertstatus.md))

*   cannot be null

*   defined in: [BilanzierungsmengeMengendaten](messwertstatus.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/Messwertstatus.schema.json#/properties/messwertstatus")

### messwertstatus Type

`string` ([Messwertstatus](messwertstatus.md))

### messwertstatus Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value                        | Explanation |
| :--------------------------- | :---------- |
| `"ABGELESEN"`                |             |
| `"ERSATZWERT"`               |             |
| `"VORSCHLAGSWERT"`           |             |
| `"NICHT_VERWENDBAR"`         |             |
| `"PROGNOSEWERT"`             |             |
| `"ENERGIEMENGESUMMIERT"`     |             |
| `"VOLAEUFIGERWERT"`          |             |
| `"FEHLT"`                    |             |
| `"ANGABE_FUER_LIEFERSCHEIN"` |             |
| `"GRUNDLAGE_POG_ERMITTLUNG"` |             |

## tagesband

Gibt an, ob die Menge als Tagesband geliefert wird

`tagesband`

*   is optional

*   Type: `boolean`

*   cannot be null

*   defined in: [BilanzierungsmengeMengendaten](bilanzierungsmengemengendaten-properties-tagesband.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/BilanzierungsmengeMengendaten.schema.json#/properties/tagesband")

### tagesband Type

`boolean`

## bilanzierungsmethode

Mit dieser Aufzählung kann zwischen den Bilanzierungsmethoden bzw. -grundlagen unterschieden werden.

`bilanzierungsmethode`

*   is optional

*   Type: `string` ([Bilanzierungsmethode](bilanzierungsmethode.md))

*   cannot be null

*   defined in: [BilanzierungsmengeMengendaten](bilanzierungsmethode.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/enum/Bilanzierungsmethode.schema.json#/properties/bilanzierungsmethode")

### bilanzierungsmethode Type

`string` ([Bilanzierungsmethode](bilanzierungsmethode.md))

### bilanzierungsmethode Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value             | Explanation |
| :---------------- | :---------- |
| `"RLM"`           |             |
| `"SLP"`           |             |
| `"TLP_GEMEINSAM"` |             |
| `"TLP_GETRENNT"`  |             |
| `"PAUSCHAL"`      |             |
| `"IMS"`           |             |

## startdatum

Beginn des Zeitraums der Menge

`startdatum`

*   is optional

*   Type: `string`

*   cannot be null

*   defined in: [BilanzierungsmengeMengendaten](bilanzierungsmengemengendaten-properties-startdatum.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/BilanzierungsmengeMengendaten.schema.json#/properties/startdatum")

### startdatum Type

`string`

### startdatum Constraints

**date time**: the string must be a date time string, according to [RFC 3339, section 5.6](https://tools.ietf.org/html/rfc3339 "check the specification")

## enddatum

Ende des Zeitraums der Menge

`enddatum`

*   is optional

*   Type: `string`

*   cannot be null

*   defined in: [BilanzierungsmengeMengendaten](bilanzierungsmengemengendaten-properties-enddatum.md "https://raw.githubusercontent.com/conuti-gmbh/bo4e-schema/master/schemas/v1/com/BilanzierungsmengeMengendaten.schema.json#/properties/enddatum")

### enddatum Type

`string`

### enddatum Constraints

**date time**: the string must be a date time string, according to [RFC 3339, section 5.6](https://tools.ietf.org/html/rfc3339 "check the specification")
