This document describes the strict subset of Lua that works as a great data interchange format.  The idea is similar to JSON from JavaScript, but based on Lua syntax and semantics.  When saved to disk, the extension is ".ltin" and the mime type is "application/ltin".  This is written as LTIN format (pronounced el-tin).

## Table

A table starts with `{` and ends with `}`  It can contain 0 or more key-value or value entries.

Example:

    { key = "value", "another value" }

For values without keys, their key is an integer starting at 1 and counting up for each value without a key.

The order of the keys in a table is not defined and must not be depended on by any program consuming LTIN data.

### Key

A table key can be a plain unquoted name if it follows the lua name/identifier spec.

Names (also called identifiers) in Lua can be any string of letters, digits, and underscores, not beginning with a digit. This coincides with the definition of names in most languages. (The definition of letter depends on the current locale: any character considered alphabetic by the current locale can be used in an identifier.) Identifiers are used to name variables and table fields.

The following keywords are reserved and cannot be used as names:

     and       break     do        else      elseif
     end       false     for       function  if
     in        local     nil       not       or
     repeat    return    then      true      until     while

If the key is some other value, it must be wrapped in `[` and `]` and may then contain any valid LTIN value including another table.

## Value

Value can be any lua primitive including Table as described above.

### Number

Numbers can be in decimal format or hex format if prefixed by `0x`.  Hex format is case insensitive.

    123.4
    0x433e
    0X53FE

### String

This is a normal lua string.  TODO: document for people who don't know lua.

### Multi-Line String

This is a normal lua multiline string. TODO: document for people who don't know lua.

## Comment

LTIN allows lua style single-line or multi-line comments.  If a data format allows for arbitrary whitespace it should allow comments as well.  Both are useful when humans write and/or consume the format.