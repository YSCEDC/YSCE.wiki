<b>Editor's Note:</b> This page is still in development. Information may not be complete. In the meanwhile, [the YSFlight Wiki](https://ysflightsim.fandom.com/wiki/SRF_Files) may prove instructive.

***

This page documents the primary 3d model files used in YSCE, namely the SURF (.srf) and DNM (.dnm). 


# SURF Files
The SRF, or Surface, file is the basic building block of YSFlight modeling. It can be either a stand-alone file, or embedded inside a DNM file. Unlike DNM files, SRF files contain no animation details, and as such only define the 3D geometry and basic visual properties of a mesh.

Stand-alone SRF files are commonly used for vehicle collision files, weapon skins and the main visual model for basic ground objects.

## SURF File Structure
The SRF file structure varies slightly depending on if it is embedded in a DNM file, but they are 99% similar. The SRF file has the following sections:
* Header
* Vertex Definition
* Face Definition
* YSCE Face Properties


### Header
Every SRF file will start with a single line that has SURF in it and nothing else. This tells YSCE what type of file is being processed.

```
SURF
```


### Vertex Definition
The line immediately following the SURF header is the first line of the Vertex Definition section. Every vertex is defined in a single line. There are 5 possible elements of a Vertex Definition. The coordinate order is the same as noted in the [DAT File Position Coordinate Order section](https://github.com/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables/_edit#position-coordinate-order).

1. The Prefix "V" 
2. The horizontal axis coordinate (in meters)
3. The vertical axis coordinate (in meters)
4. The longitudinal axis coordinate (in meters) 
5. An optional "R" to indicate if all the vertex has rounded shading

```
V COORDINATE#1 COORDINATE#2 COORDINATE#3 [R]
V 0.286748 0.958462 5.806995
V 0.154 0.765 1.671 R
```


### Face Definition

Faces are defined on multiple lines (typically 5 or 6), always starting with a line that is "F" and ending with a line that is "E". Outside of this, the order of the lines that define the face do not matter, but you will see most follow the same order as indicated here.

```
F
C 255 255 180 [255]
[B]
N -0.0248 0.0601 -1.4604 0 0 0.44
V 0 1 2 6
E
F
V 15 14 13 12 11 10 9 1 8 7 6 5 4 3 2 0
C 255 255 255 255
E
```

| Line Prefix | Meaning |
| --- | --- |
| F | A single-character line that defines the beginning of a face definition. No other characters allowed on this line | 
| C | The line which defines the color of the face. The first 3 integers are the 8-bit Red Green Blue (RGB) color definition of the face. Allowed values are 0 to 255. Introduced in 2018 YSFlight, and retained in YSCE, but not commonly used, is an optional final character that defines the transparency level of the face between 0 and 255, with 0 being completely transparent and 255 being completely opaque. This is the reverse scale than ZA definition in the Face Properties section.|
| B | A single-character line that indicates that the face has been assigned "Bright" status. | 
| N | The position of the face center (same coordinate system as the vertices) and the unit vector of the face's normal. <b>NOTE:</b> for faces that are double-sided, the normal is set to "0 0 0" | 
| V | The vertices that make up the face. YSCE does permit faces to be made of a nearly unlimited number of faces, however the most common faces are made of 3 or 4 vertices. The integer numbers are the vertex index (0 being first) as defined in the Vertex Definition section. So 0 = first vertex defined, 1 = second vertex defined, etc. |
| E | A single-character that defines the end of the Face Definition.|

The last line of the Face Definition section is always a single-character line "E"

### YSCE Face Properties
When SRFs are embedded inside a DNM, the Face Property section will follow the Face Definition block. There are several codes that have been retired, but still valid inputs to YSCE.

| Code | Format | Meaning |
| --- | --- | --- |
| GE | GE GROUPID FACEID FACEID, etc. with up to 32 face IDs per group | TBD on meaning | 
| GF | GF GROUPID FACEID FACEID, etc | TBD on meaning | 
| ZA | ZA FACEID VALUE FACEID VALUE... Up to 10 face / value elements per line. | The transparency or Alpha of a face with reverse scale from when defined in the Face Color line. 0 = Opaque, 255 = clear | 
| ZL | ZL FACEID FACEID FACEID ... Up to 10 face ids per line. | Sets the face as a light source and makes little round lights appear in-game. |
| ZZ | ZZ FACEID FACEID FACEID | Hides faces in CPU-rendered executable from YSFlight 2012 and earlier (no current function) |

<b>This section Under Construction</b>