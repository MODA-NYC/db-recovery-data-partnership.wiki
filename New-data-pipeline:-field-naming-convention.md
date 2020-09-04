When creating a new data pipeline conform to the established naming convention and data formatting for fields to enable joins across datasets.  The convention is modeled after the PLUTO standard, which is outlined in PLUTO's [data dictionary](https://www1.nyc.gov/assets/planning/download/pdf/data-maps/open-data/pluto_datadictionary.pdf?r=20v5).  This guide is not comprehensive and will continue to grow as new common fields emerge across RDP datasets.

**Geographic attributes**

| Field name | Data type | Output example | Description |
| :-------------: |:-------------:| :-----:|:-----|
| zipcode | `text` | 10011 | The five digit zip code |
| county | `text` | Kings | The name of the county |
| state | `text` | New York | The name of the state |