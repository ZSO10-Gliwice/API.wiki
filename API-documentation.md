Documentation of API. Description of possible attributes and outcomes.

# Output format
On the output is XML file with module-specific or general purpose tags.

# General documentation info
All modules in this documentation have following format:
## `no`. `name` (`` `short name` ``)
`text description`

### Input
Attribute | Description | Values
---------:|-------------|------------------
   `attr` | `desc`      | `possible values`

### Output
  Tag | Description | Body   | Attributes
-----:|-------------|--------|-----------
`tag` | `desc`      | `body` | `attr`

### Errors
  Id | Name   | Description | Attributes
----:|--------|-------------|-----------
`id` | `name` | `desc`      | `attr`

# Documentation
## 0. General
It is used for all modules.

### Input
Attribute | Description              | Values
---------:|--------------------------|----------------------------------------------------------------------
   client | Client name              | `android`
  version | Version number of client | Version number or `beta` – then API doesn't care about compatibility.
   module | Module name              | `lucky`

### Output
   Tag | Description             | Body          | Attributes
------:|-------------------------|---------------|-----------------------------------
   api | Generic API info        |               | `version` – API version number
 error | Message of thrown error | Error message | `name` – error name<br />Every error has also its own attributes (see Errors section).

### Errors
Id | Name           | Description                                               | Attributes
--:|----------------|-----------------------------------------------------------|--------------
 1 | runtime        | Runtime error, which should not pop out! Create issue if you see this error | These attributes are not mandatory:<br />`error_id` – id of error, with witch was problem<br />`problem_attrib` – attribute, with which was problem
 2 | db             | Database error with mysql message as body                 | `db_errno` – mysql's error number
 3 | parse          | Some kind of parse error                                  |
 4 | noAttr         | Attribute not found                                       | `attribute` – attribute, which was not found
 5 | attrNotValid   | Attribute is not valid (for invalid format – parse error) | `attribute` – attribute, which is invalid<br />`valid` _(not mandatory)_ – the best value of this attribute
 6 | nothing        | Nothing to show                                           | `name` – what exactly should be shown

## 1. Lucky numbers (`lucky`)
TODO