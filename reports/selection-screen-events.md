# Selection screens: concept and architecture

## Concept

A selection screen is the input screen of an executable ABAP program. You declare it with PARAMETERS, SELECT-OPTIONS and SELECTION-SCREEN, and SAP generates the screen, so no Screen Painter work is needed. The standard selection screen is number 1000.

Events are the hooks into that generated screen: before display (PBO), during F4 or F1 help, and after user input (PAI).

## Architecture and flow

```mermaid
flowchart TD
  A["INITIALIZATION"] --> B["AT SELECTION-SCREEN OUTPUT (PBO)"]
  B --> C["Screen 1000 displayed"]
  C -. F4 .-> V["ON VALUE-REQUEST"] -.-> C
  C -. F1 .-> Q["ON HELP-REQUEST"] -.-> C
  C -- Back / Exit / Cancel --> X["ON EXIT-COMMAND"]
  C -- Enter / Execute / click --> D["ON field / END OF / BLOCK / RADIOBUTTON GROUP"]
  D --> E["AT SELECTION-SCREEN"]
  E -- Enter / USER-COMMAND --> B
  E -- Execute --> F["START-OF-SELECTION"]
```

## Building blocks

| Piece | Role |
|---|---|
| PARAMETERS | Single value input |
| SELECT-OPTIONS | Ranges and multiple values (SIGN, OPTION, LOW, HIGH) |
| MODIF ID | Groups elements; read in screen-group1 |
| USER-COMMAND | Triggers a round trip on click |
| SCREEN table | Element attributes, changed with LOOP AT SCREEN and MODIFY SCREEN |
| OBLIGATORY / DEFAULT | Mandatory input / starting value |
| sscrfields-ucomm | Function code of the user action |

## What to write where

| Event | Write here |
|---|---|
| INITIALIZATION | Dynamic defaults |
| OUTPUT | Hide, disable or highlight fields |
| ON VALUE-REQUEST | Custom F4 list |
| ON HELP-REQUEST | Custom F1 help |
| ON field | Single field validation |
| ON END OF | Checks on a whole select-option table |
| ON BLOCK / RADIOBUTTON GROUP | Checks on related fields |
| AT SELECTION-SCREEN | Cross-field checks, button handling |
| ON EXIT-COMMAND | Cleanup |
| START-OF-SELECTION | Main data selection |

## Example skeleton

```abap
TABLES: vbak, ekko.
PARAMETERS: r_sd RADIOBUTTON GROUP g1 DEFAULT 'X' USER-COMMAND typ,
            r_mm RADIOBUTTON GROUP g1.
SELECT-OPTIONS: s_vbeln FOR vbak-vbeln MODIF ID sd,
                s_ebeln FOR ekko-ebeln MODIF ID mm.

AT SELECTION-SCREEN OUTPUT.
  LOOP AT SCREEN.
    IF ( screen-group1 = 'SD' AND r_sd <> 'X' ) OR
       ( screen-group1 = 'MM' AND r_mm <> 'X' ).
      screen-active = 0.
      MODIFY SCREEN.
    ENDIF.
  ENDLOOP.
```

## References

- [SAP ABAP docs: AT SELECTION-SCREEN events](https://help.sap.com/doc/abapdocu_750_index_htm/7.50/en-US/abapat_selection-screen_events.htm)

- [SAP Help: selection screen processing (older release)](https://help.sap.com/saphelp_470/helpdata/en/56/1eb6c705ad11d2952f0000e8353423/content.htm?no_cache=true)
