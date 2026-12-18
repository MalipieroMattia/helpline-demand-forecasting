# Data

`dataset-ISTAC_C00054A_000005_1.25_20260517223135.tsv` is the file as exported from the
publisher. It has not been edited.

| | |
|---|---|
| Source | Instituto Canario de Estadística (ISTAC) |
| Dataset | *Llamadas pertinentes al servicio 016 según persona que efectúa la llamada. España y provincias de Canarias por meses* |
| Dataset code | C00054A_000005 |
| Part of | *Recopilación de Estadísticas sobre Violencia de Género* (statistical operation C00054A) |
| Data provider named by ISTAC | Ministerio de Igualdad |
| Version | 1.25, exported on 17 May 2026 (the version and the export time are in the file name) |
| Coverage | March 2011 to March 2026, monthly |
| Catalogue page | <https://datos.canarias.es/catalogos/estadisticas/dataset/urn-siemac-org-siemac-metamac-infomodel-statisticalresources-dataset-istac-c00054a_000005> |

ISTAC updates this dataset every month, so the version online is newer than this file. The
analysis uses this file so that its numbers can be reproduced.

## Contents

2,896 rows, one for each combination of month (181), territory (4) and caller category (4).

| Column | Meaning |
|---|---|
| `MEDIDAS#es`, `MEDIDAS_CODE` | The measure. Always pertinent calls to 016 (`LLAMADAS_016`). |
| `TIME_PERIOD#es`, `TIME_PERIOD_CODE` | Month, as `03/2011` and `2011-M03`. |
| `TERRITORIO#es`, `TERRITORIO_CODE` | Spain (`ES`), Canary Islands (`ES70`), Las Palmas (`ES701`), Santa Cruz de Tenerife (`ES702`). |
| `LLAMADA_016_PERSONA#es`, `LLAMADA_016_PERSONA_CODE` | Who called: the woman herself (`USUARIA`), a relative or close person (`FAMILIAR_PERSONA_ALLEGADA`), other (`_O`), total (`_T`). |
| `OBS_VALUE` | Number of calls. |
| last three columns | Observation notes. Empty in this file. |

The analysis uses the rows for Spain and the total over caller categories: 181 monthly values.

## Reuse

ISTAC's legal notice allows reuse of its data for commercial and non-commercial purposes under
these conditions, among others: cite the source, state the date of the last update, and do not
distort the meaning of the information. The full text is at
<https://www.gobiernodecanarias.org/istac/aviso_legal.html>.

Fuente: Instituto Canario de Estadística (ISTAC).
