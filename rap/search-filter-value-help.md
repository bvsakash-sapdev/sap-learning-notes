# Search, filter and value help in RAP

In a RAP app with Fiori Elements, you add these features with CDS annotations. No UI code is needed.

**Example:** a travel app where users search by customer or description, filter by status, and pick a customer from a list.

## Search

Lets users type free text to find records.

```abap
@Search.searchable: true
define view entity ZC_Travel as select from ...
{
  @Search.defaultSearchElement: true
  customer_id,

  @Search.defaultSearchElement: true
  description
}
```

## Filter

Adds fields to the filter bar.

```abap
@UI.selectionField: [{ position: 10 }]
overall_status;

@UI.selectionField: [{ position: 20 }]
customer_id;
```

## Value help (F4)

Lets users pick a value from a list instead of typing it.

**1. Create the value help view**

```abap
define view entity ZI_CUSTOMER_VH
  as select from zcustomer
{
  key customer_id,
      company_code,
      name
}
```

**2. Link it to the field in the consumption view**

```abap
@Consumption.valueHelpDefinition: [{
  entity: { name: 'ZI_CUSTOMER_VH', element: 'customer_id' },
  additionalBinding: [{ localElement: 'company_code',
                        element: 'company_code' }]
}]
customer_id;
```

- `localElement` is the field in your view.
- `element` is the matching field in the value help view.

You don't need an association for the value help itself. Add one only if you also want to use fields from the customer view, such as the name.

**At runtime:** the user opens the field's value help, the list loads from the view, and the chosen value is filled in.
