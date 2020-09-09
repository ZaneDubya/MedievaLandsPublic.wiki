Current MedievaLands Map Data

(Ys/Tw/Cw maps, as re-implemented by MedievaLands)

The original game's map format was restricted in that only two wall textures could be used per map. The same floor texture was used throughout the map (although there was also the option to use water, lava, and pit textures). The original games had hardcoded tile decorations (column in Ys, expanded to two types of columns, pile of bones, shrine, etc in Tw) and wall decorations (tapestry hanging, doors). If a tile had a decoration, it would always use the map floor texture. There was no distance or ceiling textures. Doors were not merely decorations, but also changed blocking (IIRC, the white doors were 'always pass unless overridden by script' and the brown doors were 'never pass unless overridden by script'). There could only be 255 scripts per map, and scripts could only be invoked on arrival into the tile, and four scripts for facing/item/spell use.

Current MedievaLands map format:

            BinaryFileWriter writer = new BinaryFileWriter(path, false);
            // header is 16 bytes:
            writer.Write((ushort)55353); // magic number indicating map
            writer.Write((ushort)0x0001); // map version
            writer.Write((byte)16); // tile width
            writer.Write((byte)16); // tile height
            writer.Write((byte)map.Header[0]); // first wall index
            writer.Write((byte)map.Header[1]); // second wall index
            writer.Write((byte)map.Header[2]); // floor index
            while (writer.Position != 16) {
                writer.Write((byte)0x00);
            }
            // each tile is 16 bytes, only 13 bytes are used:
            for (int i = 0; i < map.Tiles.Length; i++) {
                writer.Write((byte)map.Tiles[i].Data[0]); // walls
                writer.Write((byte)map.Tiles[i].Data[1]); // n door / wall deco
                writer.Write((byte)map.Tiles[i].Data[2]); // e door / wall deco
                writer.Write((byte)map.Tiles[i].Data[3]); // s door / wall deco
                writer.Write((byte)map.Tiles[i].Data[4]); // w door / wall deco
                writer.Write((byte)map.Tiles[i].Data[5]); // n exit event
                writer.Write((byte)map.Tiles[i].Data[6]); // e exit event
                writer.Write((byte)map.Tiles[i].Data[7]); // s exit event
                writer.Write((byte)map.Tiles[i].Data[8]); // w exit event
                writer.Write((byte)map.Tiles[i].Data[9]); // on enter event script
                writer.Write((byte)map.Tiles[i].Data[10]); // on enter encounter script
                writer.Write((byte)map.Tiles[i].Data[11]); // floor / whole tile obstruction / deco
                writer.Write((byte)map.Tiles[i].Data[12]); // unsure what this is
                writer.Write((byte)0); // buffer
                writer.Write((byte)0); // buffer
                writer.Write((byte)0); // buffer
            }
            writer.Close();

There's a lot of room for improvement here!

First off, I'm going to expand on the original format by allowing a map to use any wall texture desired. I will remap the existing wall textures to a new set of indexes, constant across all games. For decorations, I'll include these as a list, not one per wall. I'll add blocking to the map script itself.

In future iterations, I'll also add distance and ceiling objects, and allow decorations to be placed anywhere in the tile. This will allow placement of 3d models in the (near? far?) future.