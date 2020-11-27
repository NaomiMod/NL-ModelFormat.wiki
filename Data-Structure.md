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
| 0x00            | 04           |  Mesh Parameter            ([Check the Table](https://github.com/NaomiMod/NL-ModelFormat/wiki/Common---Parameter---ISP-TSP-Types)  )         |
| 0x04            | 04           |  Image Synth & Shading Proc.   |
| 0x08            | 04           |  Texture & Shading Proc.                 |
| 0x08            | 01           |  Texture size + Shadows ON/OFF (bit flag)     ([Check the Table](https://github.com/NaomiMod/NL-ModelFormat/wiki/Texture-Size-Table)  )
| 0x09            | 01           |  Texture filtering (bit flag)         ( 04 = OFF / 24 = Bilinear / A4 = trilinear? )
| 0x0A            | 01           |  U/V Flip + Clamp (bit flag)   ([Check the Table](https://github.com/NaomiMod/NL-ModelFormat/wiki/Texture-Flags-Table)  )
| 0x0B            | 01           |  SRC/DST Alpha Blending mode   ([Check the Table](https://github.com/NaomiMod/NL-ModelFormat/wiki/Texture-Flags-Table)  )
| 0x0C            | 04           |  Texture Control  (bit flag)            ([Check the Table](https://github.com/NaomiMod/NL-ModelFormat/wiki/Parameter---ISP-TSP---Common-Types)  )       
| 0x0F            | 01           |  Texture color format        (RGB1555/ARGB1555/RGB565/RGB4444/ARGB4444)  |
| 0x10            | 04           |  Centroid of mesh, X Coordinate (Float)                      |
| 0x14            | 04           |  Centroid of mesh, Y Coordinate (Float)                      |
| 0x18            | 04           |  Centroid of mesh, Z Coordinate (Float)                      |
| 0x1C            | 04           |  Bounding radius of mesh (Float)                             |
| 0x20	          | 01           |  Texture number              (in PVR archive or mem offset)  | 
| 0x24	          | 04           |  Specular light value                 (? bitflag )           |
| 0x28	          | 04           |  Light value                 (Float  -3.5 + 3.5)         |
| 0x2C	          | 04	         |  Transparency value	        (Float)    |
| 0x30	          | 04           |  Vertex Color - RED                         (Float)           |                                                   
| 0x34	          | 04           |  Vertex Color - GREEN                       (Float)           |                      
| 0x38	          | 04           |  Vertex Color - BLUE                        (Float)           |
| 0x3C	          | 04	         |  Specular Transparency value *UNUSED*	        (Float)    |
| 0x40	          | 04           |  Specular Light - RED                         (Float)           |
| 0x44	          | 04           |  Specular Light - GREEN                         (Float)           |
| 0x48	          | 04           |  Specular Light - BLUE                         (Float)           |
| 0x4C            | 04           |  Total Mesh Vertex data length                               |





# Polygon Header


| Address         | Length (hex) | Description                                                  |
| ----------------|--------------|------------------------------------------------------------- | 
| 0x00            | 08           |  Polygon Instructions                                        |
| 0x00            | 04           |  Polygon Type:  ([Check the Table](https://github.com/NaomiMod/NL-ModelFormat/wiki/Common---Poly-Type-Flags)  )                    
| 0x04            | 04           |  Total verts ( Regular-Type ) or Total verts / 3 ( Triple-Type)   | 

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
