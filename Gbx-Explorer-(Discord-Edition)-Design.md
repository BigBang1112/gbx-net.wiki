## /gbx

Imports a Gbx file to work with.

### Main node

- Embed
  - Mono-spaced table with property name and values
- Interaction
  - **Select menu** to select a property
  - **Export** that responds with an attachment of the modified Gbx file
  - **Up, Down, Left, and Right** arrows to adjust the table visibility
  - **Gbx properties** to view Gbx specific parameters like header sizes, compression types, etc.
  - **Mobile mode** to render features in a tidier form on a mobile device

### Table

Table is a form of content to display node properties. It has 2 columns.

- **Name**
  - Shows the property name as in C#
  - Max length is `32` (`22` in *Mobile mode*)
- **Name**
  - Shows the value formatted to certain forms (to be specified)
  - Max length is `24` (`14` in *Mobile mode*)
