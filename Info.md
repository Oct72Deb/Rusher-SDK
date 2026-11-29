# Rusher — ONRUSH File Format Documentation

Technical documentation of the file formats and game assets used by **ONRUSH**.

This project aims to identify, understand, extract, decode and eventually rebuild game resources.

The documentation focuses on file structures, binary formats, texture encoding, compression, 3D models, animations, physics and audio.

**Legend:**
- ✅ Known format or documented technical purpose.
- ⚠️ Known general purpose, but game-specific implementation needs verification.
- ❓ Proprietary format requiring reverse engineering.

---

# 1. Audio Formats

| Extension | Description |
|---|---|
| `.WEM` | **Wwise Encoded Media.** Audio resource encoded using Audiokinetic Wwise. Contains compressed audio data, such as sound effects, music and voice recordings. |
| `.BNK` | **Wwise SoundBank.** Audio bank containing sound resources, event definitions, playback settings and references to audio streams. |

# 2. Texture and Image Formats

| Extension | Description |
|---|---|
| `.GTX` | ⚠️ Texture Conditioner. Yeah.. the same thing with gmp file. but, gmp it's for "Mapping texture" for me, and gtx for "Texture". |
| `.PNG` | **Portable Network Graphics.** Lossless raster image format supporting alpha transparency. |
| `.JPG` | **JPEG Image.** Lossy raster image format, commonly used for photographic content. |
| `.DDS` | **DirectDraw Surface.** GPU texture container supporting compressed formats, mipmaps, cubemaps and volume textures. |
| `.PSB` | **Particle Script Conditioner.** It's not a Adobe Photoshop shit document format, but a conditioner for Evo-x, idk why. |

## 2.1 PlayStation 4 Texture Encoding

PlayStation 4 textures are not necessarily stored as conventional images.

The PS4 uses AMD GCN-based graphics hardware and Sony's GNM graphics API.

Textures can use GPU-specific memory layouts that require additional processing before they can be displayed or edited.

### Texture compression

Possible texture formats include:

| Format | Description |
|---|---|
| BC1 / DXT1 | Block compression for RGB textures, with optional 1-bit transparency. |
| BC2 / DXT3 | Block compression with explicit alpha information. |
| BC3 / DXT5 | Block compression with interpolated alpha information. |
| BC4 | Single-channel texture compression. |
| BC5 | Two-channel compression, commonly used for normal maps. |
| BC6H | HDR texture compression. |
| BC7 | High-quality block compression supporting RGB and RGBA textures. |

These formats generally encode pixels in 4×4 blocks.

### Swizzling and Tiling

PS4 GPU textures can use tiled memory layouts instead of conventional linear pixel ordering.

**Swizzling** changes the physical arrangement of texture data in memory.

**Tiling** organizes the texture into smaller memory regions to improve GPU access efficiency.

This means that extracting the compressed pixel data is not always enough to reconstruct the original image.

A proper texture decoder may need to perform:

1. Binary texture extraction.
2. Texture format identification.
3. GPU memory layout identification.
4. Deswizzling / detiling.
5. Block decompression.
6. Mipmap reconstruction.
7. Conversion to a standard image format such as PNG.

### GNF — GPU Native Format

GNF is Sony's GPU-oriented texture resource format.

It describes GPU texture resources, including information such as:

- Texture dimensions.
- Pixel format.
- GPU memory layout.
- Mipmap levels.
- Array slices.
- Texture type.
- Data alignment.

The texture data itself may use GPU-specific layouts.

**Important:** GNF is a known PS4 graphics resource format, but the presence of a particular extension does not prove that the file is GNF.

---

# 3. 3D Models and Geometry

| Extension | Description |
|---|---|
| `.OBJECTS` | **Json DATA game object.** Geometry interchange format storing vertices, normals, UV coordinates and polygon faces. |
| `.GMP` | ❓ Texture Conditioner. Idk why Codemaster has this idea to compress and encoding this fucking texture. |
| `.GSO` | ❓ Scene Object Conditioner. Object files linked to the Evo Engine. |
| `.PHY` | ⚠️ Havoc Physics resource. The huge engine physics for Onrush, realy important. |
| `.MRN` | ❓ Proprietary resource format. |
| `.MRARIG` | ⚠️ Name suggests skeletal rigging information, potentially including bone hierarchies and skeleton definitions. |
| `.MRCTRL` | ⚠️ Name suggests animation or control-related information. |
| `.MRPRIG` | ⚠️ Name suggests rig-related data. Exact purpose requires verification. |

# 4. Physics, Gameplay and AI

| Extension | Description |
|---|---|
| `.PHY` | Physics and collision resource. Potentially used for collision meshes, physical shapes and collision properties. |
| `.KBBODY` | ❓ Potentially related to character body or physics definitions. |
| `.AIDEF` | ⚠️ Potentially contains AI definitions or behaviour configuration. |
| `.VDEF` | ⚠️ Definition resource. Internal purpose remains unknown. |
| `.ANM` | ⚠️ Animation resource. Potentially stores animation sequences, skeletal transformations and timing information. |
| `.WBS` | ❓ Proprietary resource format. |

# 5. Levels and Game Resources

| Extension | Description |
|---|---|
| `.LVL` | ⚠️ Level resource JSON. Potentially contains level configuration, scene information or references to other resources. |
| `.OBJECTS` | ⚠️ Object resource or object database. Potentially references objects placed within a level or scene. |
| `.PNL` | ❓ Weard panel language. This is not lua, but a wtf language created by the Onrush Team |
| `.NMB` | ❓ Proprietary resource format. |
| `.MNA` | ❓ Proprietary resource format. |
| `.GPSO` | ❓ Fx Conditioner resource format. |

# 6. Archives and Proprietary Containers

| Extension | Description |
|---|---|
| `.NSA` | ❓ Idk what is this, but i have the potetial magic header, "09 00 00 10 00 00 00 77 77 77 3F 00 00 F0 41". |
| `.CTL` | ⚠️ Weard Codemarster language. |
| `.LOC` | ⚠️ Localisation Conditioner. Potentially the localisation of the scene objects. |
| `.FNT` | ⚠️ BMFont format. Deffinition font shit. |

# 7. Video

| Extension | Description |
|---|---|
| `.BK2` | **Bink Video 2.** Proprietary video format developed by RAD Game Tools. Used for pre-rendered cinematics and video sequences. |

# 8. Configuration and Structured Data

| Extension | Description |
|---|---|
| `.JSON` | **JavaScript Object Notation.** Text-based structured data format supporting objects, arrays, strings, numbers and boolean values. |
| `.XML` | **Extensible Markup Language.** Structured markup language used to represent hierarchical information. |
| `.CFG` | **Configuration File.** Stores application or game configuration parameters. |
| `.CSV` | **Comma-Separated Values.** Tabular data format using rows and columns. |
| `.TXT` | **Plain Text.** Unformatted text file. |
| `.H` | **C/C++ Header File.** Contains declarations, structures, classes, functions, constants and definitions. |
| `.DOCX` | Microsoft Word document using the Office Open XML format. Internally a ZIP archive containing XML documents and associated resources. |

---

# 9. Reverse Engineering

Unknown ONRUSH file formats must be investigated before assigning them a definitive purpose.

The following information should be collected for each format:

### Binary structure
- Magic bytes / file signature.
- Header size.
- Version information.
- Number of sections.
- Offsets and data sizes.
- Alignment requirements.
- Endianness.

### Compression
- Compression algorithms.
- Compressed and decompressed sizes.
- Block structures.
- Internal data streams.

### Resource identification
- Texture references.
- Model references.
- Animation references.
- Audio references.
- Level and object dependencies.

### Texture investigation
- Pixel format identification.
- GPU tiling mode.
- Swizzling algorithm.
- Mipmap layout.
- Block compression format.
- Texture dimensions and alignment.

---

# 10. Project Objectives

Rusher aims to progressively understand the ONRUSH resource ecosystem.

Long-term objectives:

- Identify proprietary file formats.
- Document binary structures.
- Extract game resources.
- Decode and rebuild textures.
- Extract 3D models and animations.
- Understand physics and collision resources.
- Reconstruct resource dependencies.
- Develop tools for reading and writing game assets.

**Documentation status:** Work in progress.

All unconfirmed format descriptions are hypotheses and should not be considered definitive technical specifications.