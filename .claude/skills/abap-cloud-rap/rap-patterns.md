# RAP patterns

Templates for a managed, draft-enabled BO with a UUID key. Replace
`<Name>`, `<Alias>` and field names. Adapt — don't paste blindly.

## Behavior definition (base BO)

```abap
managed implementation in class zbp_r_<name> unique;
strict ( 2 );
with draft;

define behavior for ZR_<Name> alias <Alias>
persistent table za_<name>
draft table zd_<name>
etag master LocalLastChangedAt
lock master total etag LastChangedAt
authorization master ( global )
{
  field ( readonly ) <Name>UUID, CreatedBy, CreatedAt, LastChangedBy, LastChangedAt, LocalLastChangedAt;
  field ( numbering : managed ) <Name>UUID;

  create;
  update;
  delete;

  validation validateStatus on save { create; field Status; }
  determination setInitialStatus on modify { create; }

  draft action Edit;
  draft action Activate optimized;
  draft action Discard;
  draft action Resume;
  draft determine action Prepare { validation validateStatus; }

  mapping for za_<name>
  {
    <Name>UUID         = <name>_uuid;
    Status             = status;
    CreatedBy          = created_by;
    CreatedAt          = created_at;
    LastChangedBy      = last_changed_by;
    LastChangedAt      = last_changed_at;
    LocalLastChangedAt = local_last_changed_at;
  }
}
```

Notes:
- `authorization master ( global )` requires implementing `get_global_authorizations`
  in the handler.
- Every validation that should run before draft activation must be listed in
  `draft determine action Prepare`.

## Validation

```abap
METHOD validateStatus.
  READ ENTITIES OF zr_<name> IN LOCAL MODE
    ENTITY <Alias>
      FIELDS ( Status ) WITH CORRESPONDING #( keys )
    RESULT DATA(entities).

  LOOP AT entities INTO DATA(entity).
    " clear previous messages of this validation
    APPEND VALUE #( %tky        = entity-%tky
                    %state_area = 'VALIDATE_STATUS' ) TO reported-<alias>.

    IF entity-Status IS INITIAL.
      APPEND VALUE #( %tky = entity-%tky ) TO failed-<alias>.
      APPEND VALUE #( %tky        = entity-%tky
                      %state_area = 'VALIDATE_STATUS'
                      %msg        = new_message_with_text(
                                      severity = if_abap_behv_message=>severity-error
                                      text     = 'Status is mandatory' )
                      %element-Status = if_abap_behv=>mk-on ) TO reported-<alias>.
    ENDIF.
  ENDLOOP.
ENDMETHOD.
```

## Determination

```abap
METHOD setInitialStatus.
  READ ENTITIES OF zr_<name> IN LOCAL MODE
    ENTITY <Alias>
      FIELDS ( Status ) WITH CORRESPONDING #( keys )
    RESULT DATA(entities).

  DELETE entities WHERE Status IS NOT INITIAL.
  CHECK entities IS NOT INITIAL.

  MODIFY ENTITIES OF zr_<name> IN LOCAL MODE
    ENTITY <Alias>
      UPDATE FIELDS ( Status )
      WITH VALUE #( FOR e IN entities ( %tky = e-%tky  Status = 'O' ) )
    REPORTED DATA(update_reported).

  reported = CORRESPONDING #( DEEP update_reported ).
ENDMETHOD.
```

## Consumer side: classrun with EML + COMMIT ENTITIES

Only here (outside the BO implementation) is `COMMIT ENTITIES` allowed.

```abap
CLASS zcl_<name>_demo DEFINITION PUBLIC FINAL CREATE PUBLIC.
  PUBLIC SECTION.
    INTERFACES if_oo_adt_classrun.
ENDCLASS.

CLASS zcl_<name>_demo IMPLEMENTATION.
  METHOD if_oo_adt_classrun~main.
    MODIFY ENTITIES OF zr_<name>
      ENTITY <Alias>
        CREATE FIELDS ( Status )
        WITH VALUE #( ( %cid = 'C1'  Status = 'O' ) )
      MAPPED DATA(mapped)
      FAILED DATA(failed)
      REPORTED DATA(reported).

    IF failed IS NOT INITIAL.
      out->write( 'Create failed' ).
      RETURN.
    ENDIF.

    COMMIT ENTITIES
      RESPONSE OF zr_<name>
      FAILED DATA(commit_failed)
      REPORTED DATA(commit_reported).

    out->write( |Committed. Failed entries: { lines( commit_failed-<alias> ) }| ).
  ENDMETHOD.
ENDCLASS.
```
