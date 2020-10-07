NlObj format is a triangle strips oriented format, that does not require face data to build model geometry.

#  Data Structure

Each model is created by following this sequence:

`Model Header` --> `Mesh Struct` -->
`Polygon 1 Header` --> `Vertex 1 Struct` --> `Polygon 2 Header` --> `Vertex 2 Struct`...

Upon Mesh reaches specified lenght in Mesh struct, therefore it is concluded, one of these scenarios will happen:

* New Mesh Struct is appended, with relative Polygon Headers and Vertex Structs following up.

OR 

* Model End Struct


# Face-Generation

Face building formula is based on incremental vertex sequence: `(0, 1, 2)` `(1, 2, 3)` `(2, 3, 4)`...





#  Header

| Address         | Length (hex) | Description                                                  |
| ----------------|--------------| -------------------------------------------------------------|
| 0x0             | 18           |  Model header                                                |
| 0x0             | 08           |  Naomi Lib Magic: 01 00 00 00 **01** 00 00 00 *              | 
|                 |              |            Please note "01" at 0x4 could vary in 02-03-04-05 |
| 0x8             | 08           |  ID 1                                                        |
| 010             | 08           |  ID 2                                                        |



# Mesh Struct

| Address         | Length (hex) | Description                                                  |
| ----------------|--------------|------------------------------------------------------------- |
| 0x00            | 50           |  Mesh Instructions                                           |  	
| 0x00            | 08           |  Mesh Rendering settings                                     |
| 0x00            | 01           |  Ambient lighting            (2C use / 3C don't use)         |
| 0x03            | 01           |  Transparency                ( 80 Don't use / 82 - 83 Use)   |
| 0x20	          | 01           |  Texture number              (in PVR archive or mem offset)  | 
| 0x28	          | 04           |  Light value                 (00 00 80 3F = normal )         |
| 0x2C	          | 04	         |  Transparency value	        (00 00 80 3F = 100% opacity)    |
| 0x30	          | 04           |  RED                         (00 00 80 3F = 100% )           |                                                   
| 0x34	          | 04           |  GREEN                       (00 00 80 3F = Full )           |                      
| 0x38	          | 04           |  BLUE                        (00 00 80 3F = Full )           |
| 0x4C            | 04           |  Total Mesh Vertex data lenght                               |



# Polygon Header

| Address         | Length (hex) | Description                                                  |
| ----------------|--------------|------------------------------------------------------------- | 
| 0x00            | 08           |  Polygon Instructions                                        |
| 0x00            | 04           |  Polygon Render:                                             | 
|                 |              |  - Poly Type 1:   (X1 Draw both sides / X2 Draw front)       |
|                 |              |  - Poly Type 2:   (X8-XF , draw only as separate triangles   |
| 0x04            | 04           |  For Poly Type 1 = Total verts, Poly type 2 = Tot.verts /3   | 

# Type A Vertex Struct

| Address         | Length (hex) | Description                                                  |
| ----------------|--------------|------------------------------------------------------------- |
| 0x0	          | 20           |  Vertex Type A                                               |
| 0x0	          | 04           |  X        (Float)                                            |
| 0x4	          | 04           |  Y        (Float)                                            |
| 0x8	          | 04           |  Z        (Float)                                            |
| 0xC	          | 04           |  X Normal (Float)                                            |
| 0x10            | 04           |  Y Normal (Float)                                            |
| 0x14            | 04           |  Z Normal (Float)                                            |
| 0x18            | 04           |  U        (Float)                                            |
| 0x1C            | 04           |  V        (Float)                                            |


# Type B Vertex Struct:

* Please note, Type B acts as a pointer to an existing vertex.

To find target offset:`current Vertex Type B offset - ( FF FF FF F8 - Vertex Pointer)`



| Address         | Length (hex) | Description                                                  |
| ----------------|--------------|------------------------------------------------------------- |
| 0x0	          | 08           |  Vertex Type B                                               |
| 0x0	          | 04           |  NaN value to detect Type B (XX XX **FF 5F** or XX XX **FE 5F**)  |
| 0x4	          | 04           |  Vertex Pointer                                                |


# Model End Struct:

| Address         | Length (hex) | Description                                                  |
| ----------------|--------------|------------------------------------------------------------- | 
| 0x0             | 08           |  Model End                                                   |
| 0x0             | 04           |  00 00 00 00                                                 |
| 0x2             | 04           |  Total Vertex of model                                       |


_______

Notes:

If you are using this for your projects, give due credits to Vincent!