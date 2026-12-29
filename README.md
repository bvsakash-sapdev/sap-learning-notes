# 📚 SAP Learning Notes

My working notes on SAP development, written as I learn and build. Use them, question them and help me improve them.

| Topic | Notes |
| --- | --- |
| **Reports** | [Selection screens: events, order and what to write in each](reports/selection-screen-events.md) |
| **RAP** | [Overview](rap/overview.md) |
| | [Search, filter and value help](rap/search-filter-value-help.md) |
| | [Custom entity vs table function](rap/custom-entity-vs-table-function.md) |
| **OData** | [OData V2 with SEGW](odata/segw-guide.md) |

## Selection screen events in short
A selection screen is the input screen of an ABAP report. Its events run in this order:

1. `INITIALIZATION`: set dynamic defaults.
2. `AT SELECTION-SCREEN OUTPUT`: hide or change fields before the screen is shown.
3. `AT SELECTION-SCREEN`: validate the input after the user acts.
4. `START-OF-SELECTION`: select and process the data.

The [full note](reports/selection-screen-events.md) covers F1, F4, field and block level events, with an example.

## Using these notes
The code samples explain concepts and are not production-ready. Names starting with `Z` are examples. Check behavior in your own system, as it can differ between SAP releases.

Found a mistake or have something to add? Open an issue or a pull request. Please share only your own work, never code or data from an employer or client.
