**Gbx Explorer (Discord Edition)** is a logical part of the general purpose **GBX.NET Discord bot**. It is focused on general Gbx file exploration.

## /gbx

Imports a Gbx file to work with.

### State

Gbx state is stored as serialized bytes in an encrypted-at-rest database due to resilient reasons. On each modification, the Gbx is automatically serialized and stored in the database.

### Protected mode

- If executed by the command's user, the message is modified
- If executed by other users, an ephemeral response is spawned

### Table

Table is a form of content to display node properties. It has 2 columns.

- **Name**
  - Shows the property name as in C#
  - Max length is `32` (`22` in *Mobile mode*)
- **Value**
  - Shows the value formatted to certain forms (to be specified)
  - Max length is `24` (`14` in *Mobile mode*)

### Main node

Main node is the initial response of the `/gbx` command. It shows primary information about the imported Gbx.

- Embed
  - Mono-spaced table with property name and values
- Interaction
  - **Select menu**
    - Selecting a property spawns the **Property** response
  - **Export**
    - Responds with an always-ephemeral attachment of the Gbx stored in the database (with all applied modifications)
  - **Up, Down, Left, and Right** arrows
    - Adjust the table visibility
    - [Protected mode](#protected-mode)
  - **Gbx properties**
    - View Gbx-specific parameters like header sizes, compression types, etc.
    - [Protected mode](#protected-mode)
  - **Mobile mode**
    - Render features in a tidier form on a mobile device
    - [Protected mode](#protected-mode)

### Property

Property is an always-ephemeral response that shows in-depth information about the selected node property.