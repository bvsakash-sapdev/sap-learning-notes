# Custom entity vs table function

Both return data that doesn't come from a simple table read. The main difference is where the logic runs.

| | Custom entity | Table function |
| --- | --- | --- |
| Implemented with | ABAP class | AMDP method in SQLScript |
| Interface | `IF_RAP_QUERY_PROVIDER` | `IF_AMDP_MARKER_HDB` |
| Runs on | Application server | SAP HANA |
| Used through | OData service | ABAP SQL or other CDS views |
| Good for | BAPIs, external APIs, calculated data | Large data volumes, window functions, complex joins |

## Rule of thumb

- Logic **outside** the database, such as an API or BAPI call: **custom entity**
- **Data-heavy** logic that HANA can process: **table function**

First check whether a normal CDS view can do the job. It is usually simpler to maintain.

With a custom entity, your class must handle paging, sorting, filtering and the total count itself.
