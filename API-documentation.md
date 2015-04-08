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
 0 | db             | Database error with mysql message as body                 | `db_errno` – mysql's error number
 1 | parse          | Some kind of parse error                                  |
 2 | no_attr        | Attribute not found                                       | `attribute` – attribute, which was not found
 3 | attr_not_valid | Attribute is not valid (for invalid format – parse error) | `attribute` – attribute, which is invalid<br />`valid` _(not mandatory)_ – the best value of this attribute
 4 | nothing        | Nothing to show                                           | `name` – what exactly should be shown

## 1. Lucky numbers (`lucky`)
TODO