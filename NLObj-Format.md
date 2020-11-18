NlObj format is a triangle strips oriented format, that does not require face data to build model geometry.

#  Data Structure

Each model is created by following this sequence:

`Model Header` --> `Mesh Struct` -->
`Polygon 1 Header` --> `Vertex 1 Struct` --> `Polygon 2 Header` --> `Vertex 2 Struct`...

Upon Mesh reaches specified length in Mesh struct, therefore it is concluded, one of these scenarios will happen:

* New Mesh Struct is appended, with relative Polygon Headers and Vertex Structs following up.

OR 

* Model End Struct


# Face-Generation

Face building formula is based on incremental vertex sequence: `(0, 1, 2)` `(1, 2, 3)` `(2, 3, 4)`...





#  Header

| Address         | Length (hex) | Description                                                  |
| ----------------|--------------| -------------------------------------------------------------|
| 0x00            | 18           |  Model header                                                |
| 0x00            | 08           |  Naomi Lib Magic: 01 00 00 00 **01** 00 00 00 *              | 
|                 |              |            Please note "01" at 0x4 could vary in 02-03-04-05 |
| 0x08            | 04           |  Centroid of object, X Coordinate (Float)                    |
| 0x0C            | 04           |  Centroid of object, Y Coordinate (Float)                    |
| 0x10            | 04           |  Centroid of object, Z Coordinate (Float)                    |
| 0x14            | 04           |  Bounding radius of object (Float)                           |



# Mesh Struct

| Address         | Length (hex) | Description                                                  |
| ----------------|--------------|------------------------------------------------------------- |
| 0x00            | 50           |  Mesh Instructions                                           |  	
| 0x00            | 08           |  Mesh Rendering settings                                     |
| 0x00            | 01           |  Ambient lighting            (2C use / 3C don't use)         |
| 0x03            | 01           |  Transparency                ( 80 Don't use / 82 - 83 Use)   |
| 0x08            | 01           |  Texture dimensions          ([Check Texture Size Table here](https://github.com/NaomiMod/blender-NaomiLib/wiki/Texture-Size-Table)  )                                        |
| 0x0F            | 01           |  Texture color format        (IRGB1555/ARGB1555/RGB565/IRGB4444/ARGB4444)  |
| 0x10            | 04           |  Centroid of mesh, X Coordinate (Float)                      |
| 0x14            | 04           |  Centroid of mesh, Y Coordinate (Float)                      |
| 0x18            | 04           |  Centroid of mesh, Z Coordinate (Float)                      |
| 0x1C            | 04           |  Bounding radius of mesh (Float)                             |
| 0x20	          | 01           |  Texture number              (in PVR archive or mem offset)  | 
| 0x28	          | 04           |  Light value                 (Float)         |
| 0x2C	          | 04	         |  Transparency value	        (Float)    |
| 0x30	          | 04           |  RED                         (Float)           |                                                   
| 0x34	          | 04           |  GREEN                       (Float)           |                      
| 0x38	          | 04           |  BLUE                        (Float)           |
| 0x4C            | 04           |  Total Mesh Vertex data length                               |

# Texture Size Table:





|      | Height|8	|16	|32	|64	|128	|256	|512	|1024  |  
|------|-------|--------|-------|-------|-------|-------|-------|-------|------|
|**Width**                | |  	 | | | | | | 
|**8**		    |   |00	|01	|02	|03	|04	|05	|06	|07
|**16**		    |   |08	|09	|0A	|OB	|OC	|OD	|OE	|OF
|**32**		    |   |10	|11	|12	|13	|14	|15	|16	|17
|**64**	             |  |18	|19	|1A	|1B	|1C	|1D	|1E	|1F
|**128**		    |   |20	|21	|22	|23	|24	|25	|26	|27
|**256**		    |   |28	|29	|2A	|2B	|2C	|2D	|2E	|2F
|**512**		    |   |30	|31	|32	|33	|34	|35	|36	|37
|**1024**		    |   |38	|39	|3A	|3B	|3C	|3D	|3E	|3F
|**8**		    |   |40	|41	|42	|43	|44	|45	|46	|47
|**16**		    |   |48	|49	|4A	|4B	|4C	|4D	|4E	|4F
|**32**		    |   |50	|51	|52	|53	|54	|55	|56	|57
|**64**		    |   |58	|59	|5A	|5B	|5C	|5D	|5E	|5F
|**128**		    |   |60	|61	|62	|63	|64	|65	|66	|67
|**256**		    |   |68	|69	|6A	|6B	|6C	|6D	|6E	|6F
|**512**		    |   |70	|71	|72	|73	|74	|75	|76	|77
|**1024**		    | |78	|79	|7A	|7B	|7C	|7D	|7E	|7F
|**8**		    | |80	|81	|82	|83	|84	|85	|86	|87
|**16**		    | |88	|89	|8A	|8B	|8C	|8D	|8E	|8F
|**32**		    | |90	|91	|92	|93	|94	|95	|96	|97
|**64**		    | |98	|99	|9A	|9B	|9C	|9D	|9E	|9F
|**128**		    | |A0	|Al	|A2	|A3	|A4	|A5	|A6	|A7
|**256**		    | |A8	|A9	|AA	|AB	|AC	|AD	|AE	|AF
|**512**		    | |B0	|B1	|B2	|B3	|B4	|B5	|B6	|B7
|**1024**		    | |B8	|B9	|BA	|BB	|BC	|BD	|BE	|BF
|**8**		    | |CO	|CI	|C2	|C3	|C4	|C5	|C6	|C7
|**16**		    | |C8	|C9	|CA	|CB	|CC	|CD	|CE	|CF
|**32**		    | |DO	|DI	|D2	|D3	|D4	|D5	|D6	|D7
|**64**		    | |D8	|D9	|DA	|DB	|DC	|DD	|DE	|DF
|**128**		    | |E0	|E1	|E2	|E3	|E4	|E5	|E6	|E7
|**256**		    | |E8	|E9	|EA	|EB	|EC	|ED	|EE	|EF
|**512**		    | |F0	|FI	|F2	|F3	|F4	|F5	|F6	|F7
|**1024**		    | |F8	|F9	|FA	|FB	|FC	|FD	|FE	|FF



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
| 0x0	          | 04           |  NaN value to detect Type B (XX XX **FF 5F** - XX XX **FB 5F**)  |
| 0x4	          | 04           |  Vertex Pointer                                                |


# Model End Struct:

| Address         | Length (hex) | Description                                                  |
| ----------------|--------------|------------------------------------------------------------- | 
| 0x0             | 08           |  Model End                                                   |
| 0x0             | 04           |  00 00 00 00                                                 |
| 0x2             | 04           |  Total Vertex of model                                       |


_______

Notes:

If you are using this for your projects, give due credits to Vincent, EgregiousGuy and The_Zocker160!