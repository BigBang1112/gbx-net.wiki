**Gbx Explorer (Discord Edition)** is a logical part of the general purpose **GBX.NET Discord bot** that is focused on general Gbx file exploration.

## /gbx

Imports a Gbx file to work with.

### State

Gbx state is stored as serialized bytes in an encrypted database due to resilient reasons. On each modification, the Gbx is automatically serialized and stored in the database.

### Table

Table is a form of content to display node properties. It has 2 columns.

- **Name**
  - Shows the property name as in C#
  - Max length is `32` (`22` in *Mobile mode*)
- **Name**
  - Shows the value formatted to certain forms (to be specified)
  - Max length is `24` (`14` in *Mobile mode*)

### Main node

Main node is the initial state of the `/gbx` command. It shows primary information about the imported Gbx.

- Embed
  - Mono-spaced table with property name and values
- Interaction
  - **Select menu** to select a property
  - **Export** that responds with an attachment of the Gbx stored in the database (with all applied modifications)
  - **Up, Down, Left, and Right** arrows to adjust the table visibility
  - **Gbx properties** to view Gbx specific parameters like header sizes, compression types, etc.
  - **Mobile mode** to render features in a tidier form on a mobile device

### Property
