# New map format

Maps are stored in 'cells' of 4x4 tiles. A given map defines its width and height in cell count. A map from the original Ys and Tw game would be 4x4 cells. 1x1 cell maps are acceptable (but so tiny!).

A map file contains a list of decorations, list of terrain textures, atmospheres...

In addition to the below, I intend to include:
- Texture blending maps, up to four layers at 16x16x4bit (128 bytes) or 32x32x4bit (512 bytes)
- Shadow maps at 16x16x1bit (32 bytes) or 32x32x1bit (128 bytes) or 64x64x1bit (512 bytes)
- Atmospheres (fog, color, lighting).
- Doodad representation.

I use "7-bit integers" to store tile data. A 7bit is a number that ranges from 0-2 billion. Values between 0-127 fit in one byte. 128-16383 fit in 2 bytes. Values less than 2 million fit in 3 bytes. This data type optimizes files size when most of the values are less than 2 million, and is 1/4 the size of a 32bit integer when values are 0-127.

    Cell Data:
    - 7bit    Name (0 = no name)
    - 7bit    Default Atmosphere
    - 7b x 33 Cell NE Z Data. Z points for entire North and East sides (8*2*2+1 shared).
    
    Tile Data:
    
    Tile Flags:
    - 7bit    Flags 
              .000 0001 = Is walkable. If 0, players cannot enter tile by walk movement,
                          regardless of adjacent tile blocking.
              .000 0010 = Has blocking data. If 0, all cardinal directions are walkable.
              .000 0100 = Has atmosphere override If 0, atmosphere is cell's atmosphere.
    
    Height Data:
    - 15b x 4  Tile Zs.
      Each tile is composed of 16 quads, with div points at corners, center, and halfway along sides.
      Hypotenuse for each quad touches center point. Each tile has its own z data for 4 points:
      W halfway side, Center, SW corner, S halfway side. Tiles take other z data from adjacent
      tiles or from the Cell NE z data.
    
    Blocking Data (if FlagBlockingData = 1):
    bits    Default blocking (can be overridden by map script)
            .... 0001 = North is default blocked
            .... 0010 = East is default blocked
            .... 0100 = South is default blocked
            .... 1000 = West is default blocked
    
    Atmosphere Data (if HasAtmosphereOverride = 1):
    7bit    Atmosphere type
    
    Decoration (Deco) Data:
    7bit    Deco count
            For each deco:
            7bit deco type
            .... deco data

    Event Data:
    7bit    Event count
            For each Event:
            7bit event type
            7bit event index (per map)

## Decoration Types (hex value):
  - 00 floor
       7bit    floor index
  - 01 2 floors with blend map
       7bit    floor index 0
       7bit    floor index 1
       7bit    blend map index
  - 02 n wall sprite
  - 03 n wall sprite
  - 04 n wall sprite
  - 05 n wall sprite
  - 7f 3d model
       sbyte   x offset from tile center
       sbyte   y offset from tile center
       sbyte   z offset from tile center
       sbyte   x rotation
       sbyte   y rotation
       sbyte   z rotation
       7bit    model index

## Event Types (hex value):
   - 00 on arrive
   - 01 on depart
   - 10 on face n
   - 11 on face e
   - 12 on face s
   - 13 on face w
   - 20 on move n
   - 21 on move e
   - 22 on move s
   - 23 on move w