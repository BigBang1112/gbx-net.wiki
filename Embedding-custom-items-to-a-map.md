GBX.NET can be effectively used to embed custom content into a map in ManiaPlanet and Trackmania (2020). You would typically want to embed:

- Custom items (`*.Item.Gbx`)
- Custom blocks (`*.Block.Gbx`)
- Custom materials (`*.Mat.Gbx`)

This does not work for TMUF and older games. For custom blocks there, use the GameData exploit instead.

## Concept of embedding

The way maps handle embedding is that an earlier data chunk (`0x01F`) contains ID references to the blocks on the map and their placement parameters. These *usually* refer to the official block set that has all of its data stored in Pak files. Items are then stored later in chunk `0x040` also as ID references with placement parameters. After that, in `0x054` data chunk, a ZIP "file" with *additional* embedded mesh data is stored.

The ZIP is structured the same way as UserData (the folder in My Documents, could be 'ManiaPlanet' or 'Trackmania2020') and the root is the *inside* of it:

- *(root)*
  - Blocks
    - *(folders and Block.Gbxs)*
  - Items
    - *(folders and Item.Gbxs)*
  - Materials
    - *(folders and Mat.Gbxs)*

> (root) means root literally, it is *not* a folder

The goal is to match these paths with the ID reference paths of blocks/items on the map.

> [!NOTE]
> In TM2020 there's a bug that sometimes the ZIP stores the full path in its fullest when you first save the map - the folders include your drive letter and also potentially the Windows username. It's nothing to be largely scared about though, as **this problem dissappears after you reload the map editor and save again**. You shouldn't store the full paths otherwise.