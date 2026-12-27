# RAP overview

The ABAP RESTful Application Programming Model (RAP) is SAP's model for building transactional apps and APIs on SAP BTP ABAP Environment and S/4HANA.

## Layers

![End-to-end RAP architecture](../images/rap-architecture.jpg)

```text
Database tables
      ↓
CDS view entities        data model
      ↓
Behavior definition      what the object can do
      ↓
Behavior implementation  business logic in ABAP
      ↓
Service definition       what is exposed
      ↓
Service binding          how it is exposed (OData V2 or V4)
      ↓
Fiori Elements app or API client
```

## Building blocks

| Part | Purpose |
| --- | --- |
| Interface view | Reusable base data model |
| Projection (consumption) view | Shapes the model for one app or service |
| Behavior definition | Create, update, delete, validations, determinations, actions, field control |
| Behavior implementation | The ABAP code behind those behaviors |
| Metadata extension | Keeps UI annotations separate from the view |
| Service definition | Lists the entities to expose |
| Service binding | Publishes the service with a protocol |

## Managed or unmanaged?

| | Managed | Unmanaged |
| --- | --- | --- |
| Who handles create, update and delete | The framework | Your code |
| Best for | New applications | Wrapping existing logic, such as BAPIs |

## Useful terms

- **Validation:** checks data and can stop a save
- **Determination:** fills or changes fields automatically
- **Action:** a business operation beyond create, update and delete, such as Approve
- **Draft:** lets users save unfinished work before activating it
