# OData V2 with SEGW

How to build an OData V2 service with SAP Gateway Service Builder, using purchase orders and banks as examples. The ABAP samples use 7.40 syntax and have not been run as a complete service.

## How a request flows

```text
Client (UI5, Postman)
      ↓  HTTP
SAP Gateway
      ↓
DPC_EXT class (your code)
      ↓
BAPI or database
      ↓
JSON or XML response
```

## Transactions

| Transaction | Use |
| --- | --- |
| `SEGW` | Build the service |
| `/IWFND/MAINT_SERVICE` | Register and activate it |
| `/IWFND/GW_CLIENT` | Test it |
| `/IWFND/ERROR_LOG` | Investigate errors |

## Create a service

1. Create a project in `SEGW`.
2. Define the entity types and entity sets.
3. Add associations, such as order header to items.
4. Generate the runtime objects.
5. Register the service in `/IWFND/MAINT_SERVICE`.

An **entity type** is like an ABAP structure. An **entity set** is like an internal table of it. Add `/$metadata` to the service URL to see the full model.

## Generated classes

| Class | Purpose |
| --- | --- |
| `MPC` | Data model, regenerated each time |
| `MPC_EXT` | Your changes to the model |
| `DPC` | Base runtime logic, regenerated each time |
| `DPC_EXT` | **Your code goes here** |

## Query options

| Option | Example |
| --- | --- |
| Filter | `/POHeaderSet?$filter=Bukrs eq '1000'` |
| Page | `/POHeaderSet?$top=5&$skip=10` |
| Sort | `/POHeaderSet?$orderby=Ebeln desc` |
| Choose fields | `/POHeaderSet?$select=Ebeln,Bukrs` |
| Include items | `/POHeaderSet?$expand=ToItems` |
| Follow navigation | `/POHeaderSet('4500000010')/ToItems` |

## Read a list

Filter first, count all matches, sort, then page. If you page before sorting, users get the wrong rows. If you count after paging, the total is wrong.

```abap
METHOD poheaderset_get_entityset.

  CONSTANTS lc_default_top TYPE i VALUE 100.

  DATA(lv_where) = io_tech_request_context->get_osql_where_clause( ).

  " Total number of matches, before paging
  IF io_tech_request_context->has_inlinecount( ) = abap_true.
    SELECT COUNT(*) FROM ekko INTO @DATA(lv_count) WHERE (lv_where).
    es_response_context-inlinecount = lv_count.
  ENDIF.

  " Limit the rows, even if the client does not send $top
  DATA(lv_top)  = COND i( WHEN is_paging-top > 0 THEN is_paging-top
                          ELSE lc_default_top ).
  DATA(lv_rows) = lv_top + is_paging-skip.

  SELECT ebeln, bukrs, lifnr
    FROM ekko
    INTO TABLE @DATA(lt_orders)
    UP TO @lv_rows ROWS
    WHERE (lv_where)
    ORDER BY ebeln.

  IF is_paging-skip > 0.
    DELETE lt_orders TO is_paging-skip.
  ENDIF.

  et_entityset = CORRESPONDING #( lt_orders ).

ENDMETHOD.
```

This sample always sorts by `ebeln`. To support `$orderby`, read `it_order`, allow only known fields and build the sort order from them.

## Read one record

```abap
METHOD poheaderset_get_entity.

  DATA ls_key LIKE er_entity.

  io_tech_request_context->get_converted_keys(
    IMPORTING es_key_values = ls_key ).

  SELECT SINGLE ebeln, bukrs, lifnr
    FROM ekko
    INTO CORRESPONDING FIELDS OF @er_entity
    WHERE ebeln = @ls_key-ebeln.

ENDMETHOD.
```

`GET_ENTITY` reads one record by key. `GET_ENTITYSET` reads a list by filter.

## Read the items of an order

With an association from header (1) to items (N), `/POHeaderSet('4500000010')/ToItems` calls the item method with the header key.

```abap
METHOD poitemset_get_entityset.

  DATA ls_header TYPE zcl_zpo_mpc=>ts_poheader.

  io_tech_request_context->get_converted_source_keys(
    IMPORTING es_key_values = ls_header ).

  IF ls_header-ebeln IS INITIAL.
    RETURN.  " do not read every item in the system
  ENDIF.

  SELECT ebeln, ebelp, matnr, menge, meins
    FROM ekpo
    INTO CORRESPONDING FIELDS OF TABLE @et_entityset
    WHERE ebeln = @ls_header-ebeln.

ENDMETHOD.
```

## Create with a BAPI

```abap
METHOD bankset_create_entity.

  DATA: ls_bank    LIKE er_entity,
        ls_address TYPE bapi1011_address,
        ls_return  TYPE bapiret2.

  io_data_provider->read_entry_data( IMPORTING es_data = ls_bank ).

  ls_address-bank_name = ls_bank-bank_name.
  ls_address-city      = ls_bank-city.

  CALL FUNCTION 'BAPI_BANK_CREATE'
    EXPORTING
      bank_ctry    = ls_bank-bank_ctry
      bank_key     = ls_bank-bank_key
      bank_address = ls_address
    IMPORTING
      return       = ls_return.

  IF ls_return-type CA 'EA'.
    CALL FUNCTION 'BAPI_TRANSACTION_ROLLBACK'.

    DATA(lo_messages) =
      me->/iwbep/if_mgw_conv_srv_runtime~get_message_container( ).
    lo_messages->add_message_from_bapi( is_bapi_message = ls_return ).

    RAISE EXCEPTION TYPE /iwbep/cx_mgw_busi_exception
      EXPORTING message_container = lo_messages.
  ENDIF.

  CALL FUNCTION 'BAPI_TRANSACTION_COMMIT'
    EXPORTING wait = abap_true.

  er_entity = ls_bank.

ENDMETHOD.
```

Check the BAPI's parameters in `SE37` on your system first. Updates follow the same pattern with `BAPI_BANK_CHANGE`.

## Deleting: never touch standard tables directly

`DELETE FROM bnka` skips SAP's checks, locks and change documents, and can leave other data pointing to a missing bank. Use a released BAPI or the standard process. For banks, that means setting the deletion flag. If there is no safe way to delete, don't offer it in the service.

## Before you go live

- Add authorization checks in `DPC_EXT`
- Always limit how many rows a request can return
- Select only the fields you need
- Return clear messages through the message container
