# Unreal Groom Importer
## Developer Notes

This document describes the internal architecture of the Unreal Groom Importer Blender Extension. It is intended for developers who wish to understand, maintain, or extend the importer.

---

# Project Structure

```
unreal_groom_importer/
│
├── blender_manifest.toml
├── __init__.py
│
├── importer.py
├── obj_parser.py
├── json_parser.py
├── hair_builder.py
├── particle_builder.py
├── group_visualizer.py
├── group_visibility.py
├── asset_loader.py
│
└── assets/
    └── Unreal Groom Assets.blend
```

---

# Overview

The importer reconstructs either native Blender Hair Curves or Blender particle hair from the OBJ and JSON files exported by the Unreal Groom Exporter plugin.

The import pipeline is intentionally split into small modules, with each module responsible for a single task.

```
OBJ
   │
   ▼
OBJ Parser
   │
   ▼
Vertex Positions
   │
   ▼

JSON
   │
   ▼
JSON Parser
   │
   ▼
Curve Metadata
   │
   ▼

Import Operator
   │
   ├── Hair Curves ──► Asset Loader ──► Finished Groom
   │
   └── Particle Hair ────────────────► Combable Groom
```

---

# Module Overview

## __init__.py

Addon entry point.

Responsibilities

- Register operators and the groom-group visibility panel
- Register import menu
- Unregister classes
- Register Blender Extension metadata

No import logic should be placed here.

---

## importer.py

Main import operator.

Responsibilities

- Display File > Import menu entry
- Read selected OBJ path
- Locate matching JSON file
- Call parsers
- Build the selected hair representation
- Configure Hair Curves assets when applicable
- Add optional Particle Hair group visualization
- Report errors

This module acts as the controller for the entire import process.

---

## obj_parser.py

Reads the exported OBJ.

Responsibilities

- Read vertex positions
- Ignore unsupported OBJ records
- Return a flat float array

The parser intentionally ignores

- Faces
- Normals
- UVs
- Materials

Only vertex positions are required.

---

## json_parser.py

Reads Groom metadata.

Responsibilities

- Load JSON
- Validate schema
- Return curve metadata

Each JSON entry describes one strand.

```
{
    "first": 108,
    "count": 46,
    "group": 0,
    "uv": [0.60, 0.95]
}
```

---

## hair_builder.py

Creates the native Blender Hair Curves object.

Responsibilities

- Create Hair Curves object
- Allocate curves
- Allocate points
- Copy positions
- Create attributes
- Apply transforms
- Disable Hair Dynamics

This module contains all Blender Hair Curves API interaction.

---

## particle_builder.py

Creates a parent guide-root mesh and one group-specific particle emitter object
with editable parent hairs per groom group.

Responsibilities

- Select a deterministic, group-balanced subset of source strands
- Reduce each source strand to the configured key count while retaining its
  root, tip, and source vertices that best preserve polyline length
- Create a parent point mesh with one vertex per guide root
- Store root UV and groom group as point attributes on the emitter
- Create a child emitter object and particle system per imported groom group
  so each group's strands can be toggled independently
- Assign guide key positions and arc-length times with
  `ParticleHairKey.co_object_set()`
- Rebuild Blender's path and child caches after key assignment
- Optionally add a Geometry Nodes preview with colored guide-root markers

The default import uses up to 100,000 parent guides, 20 segments per guide, and
no generated children. This keeps one guide per source strand for typical
assets. Reducing the guide limit or segment count trades source fidelity for
editing performance. Simple children are procedural paths derived from parent
guides, not copies of omitted source strands. Interpolated children require
emitter faces, so they are not used. Their radius is set to 2% of the median
imported guide length instead of Blender's fixed 0.2-unit default, keeping the
added density in scale with the source groom.

---

## group_visualizer.py

Adds an optional Geometry Nodes preview with a colored marker at each guide
root. Marker colors are selected from the emitter's integer `group` attribute.

---

## group_visibility.py

Adds the 3D Viewport **Groom Group Visibility** panel. Each imported group has
its own child emitter, so the panel can toggle its particle-system modifier for
viewport and render independently.

---

## asset_loader.py

Configures the imported groom.

Responsibilities

- Load Geometry Node asset
- Load material asset
- Assign Geometry Nodes modifier
- Assign material
- Assign material slots to Particle Hair group emitters
- Bind selected mesh
- Set Surface UV attribute

This module contains all Asset Library interactions.

---

# Import Pipeline

```
User selects OBJ
        │
        ▼
Locate JSON
        │
        ▼
Read OBJ
        │
        ▼
Read JSON
        │
        ▼
Validate JSON
        │
        ▼
Create Hair Curves
        │
        ▼
Copy Point Positions
        │
        ▼
Create Attributes
        │
        ▼
Apply Transform Correction
        │
        ▼
Load Geometry Nodes
        │
        ▼
Assign Material
        │
        ▼
Import Complete
```

---

# OBJ Format

The importer only reads

```
v x y z
```

All other OBJ records are ignored.

Vertex positions are stored as a flat float list.

Example

```
[
x,
y,
z,

x,
y,
z,

...
]
```

This layout is compatible with

```
hair.position_data.foreach_set()
```

which provides significantly better performance than assigning points individually.

---

# JSON Format

The importer expects

```json
{
    "curves":
    [
        {
            "first": 0,
            "count": 51,
            "group": 0,
            "uv": [0.70, 0.88]
        }
    ]
}
```

Fields

| Field | Description |
|--------|-------------|
| first | First point index in the OBJ, either global or local to its group |
| count | Number of vertices in strand |
| group | Unreal Hair Group |
| uv | Root surface UV |

The importer resolves group-local point offsets into the OBJ's concatenated
point stream. It validates that the ranges form a complete, non-overlapping
partition before building either hair representation.

---

# Hair Curves

A native Blender Hair Curves object is created using

```
bpy.ops.object.curves_empty_hair_add()
```

Blender requires an active mesh object before this operator can execute.

If no mesh is selected, the importer displays a user-friendly error instead of Blender's internal operator error.
For imported grooms, the Geometry Nodes attachment keeps the OBJ root positions
and uses the root UVs for later surface deformation rather than snapping them
again. The importer adds a radius profile; noise and loose waves are optional
and disabled by default.

---

# Particle Hair Import

The import dialog offers **Hair Curves** (the default) and **Particle Hair**.
Particle Hair uses the Blender 5.2 particle-system API. A parent point mesh
stores all guide roots and attributes; each group-specific child emitter is a
point-only mesh containing that group's roots. `use_emit_random` is disabled so
the particle roots correspond to their emitter vertices in order.

When a mesh is selected, particle import builds temporary native Hair Curves,
evaluates the same Geometry Nodes surface attachment as Hair Curves mode, and
uses those evaluated point positions for particle guides. The temporary curve
object and its data are removed after extraction. Both modes use the selected
mesh's active UV map; MetaHuman meshes may name it `DiffuseUV` rather than
`UVMap`. Without a selected mesh, guides use the imported OBJ positions
directly.

Particle systems require a uniform key count. The import dialog allows up to
20 segments (21 keys). If a strand has more points than keys, a greedy vertex
selection retains the endpoints and favors bends that preserve source
polyline length. Key times are proportional to cumulative key length.

The Blender 5.2 source implements child paths in `psys_thread_create_path()`
and evaluates them with `psys_get_particle_on_path()`. Simple children derive
their paths from parent guides, so they cannot reproduce arbitrary omitted
source strands one-to-one. `ParticleHairKey.co_object_set()` uses Blender's
object-space hair transform and sets the edited flag. After assigning keys,
the importer enters and exits Particle Edit mode to rebuild evaluated guide
and child path caches; without this, Blender can display stale default-length
paths even when the key coordinates read back correctly.

---

# Curve Allocation

Curve sizes are collected from the JSON.

Example

```
51
11
46
...
```

They are allocated using

```
hair.add_curves(sizes)
```

Blender automatically creates all required point storage.

---

# Position Copy

Point positions are reordered by the resolved JSON point starts so each
allocated curve receives the correct source strand, including grooms whose
`first` values restart at zero for each group. They are copied using

```
hair.position_data.foreach_set(
    "vector",
    vertices
)
```

Using `foreach_set()` is substantially faster than assigning positions one point at a time, making it suitable for very large grooms containing millions of points.

---

# Attributes

The importer creates two custom attributes.

## surface_uv_coordinate

```
Type

FLOAT2

Domain

CURVE
```

Stores Unreal Groom root UV coordinates.

This attribute is required by the supplied Geometry Nodes setup.

---

## group

```
Type

INT

Domain

CURVE
```

Stores the Unreal Hair Group index.

This can be used to isolate or process individual Groom groups inside Geometry Nodes.

---

# Coordinate Conversion

Unreal Engine and Blender use different coordinate systems.

The OBJ parser converts Unreal centimeters to Blender meters and flips the Y
axis. When a surface is selected, the importer then transforms those converted
positions into the surface's local space before creating Hair Curves. Blender's
empty Hair Curves operator inherits the surface world transform, so this avoids
applying the surface scale twice. Group objects retain their world transform
when parented to the groom controller. Particle Hair converts evaluated curve
positions back to world space before creating its identity-transform emitters.

The exporter writes raw Unreal positions; conversion is performed by the
importer rather than by the exporter.

---

# Object Naming

The imported Hair Curves object and its data block are automatically named using the imported filename.

Example

```
Hair_S_Pixie.obj
```

creates

```
Hair_S_Pixie
```

This makes imported grooms easier to identify in larger scenes.

---

# Asset Loading

The importer loads assets from

```
assets/
    Unreal Groom Assets.blend
```

Currently imported assets

- Geometry Nodes setup
- Hair material

The asset library can be updated independently of the Python code, allowing improvements to shaders or Geometry Nodes without modifying the importer.

---

# Geometry Nodes Setup

After import

The importer

- disables the default Hair Dynamics modifier
- adds the supplied Geometry Nodes modifier
- assigns the selected mesh as the surface object
- sets the Surface UV Attribute to

```
surface_uv_coordinate
```

This immediately enables Blender's **Deform Curves on Surface** workflow.

---

# Error Handling

The importer validates

- OBJ exists
- JSON exists
- JSON schema
- Active mesh selection
- Asset library availability

Errors are presented using Blender's operator reports to provide clear feedback without exposing internal Python exceptions.

---

# Performance Notes

The importer is designed for production Groom assets.

Performance is achieved by

- bulk curve allocation
- bulk point assignment using `foreach_set()`
- avoiding per-point Python loops whenever possible
- separating parsing from Blender API calls

The importer has been tested with Groom assets containing

- 54,394 curves
- 1,492,941 points

---

# Design Philosophy

Each module has a single responsibility.

```
importer.py

Coordinates the import.
```

```
obj_parser.py

Reads OBJ.
```

```
json_parser.py

Reads metadata.
```

```
hair_builder.py

Creates Hair Curves.
```

```
asset_loader.py

Assigns assets.
```

Keeping responsibilities isolated makes the importer easier to maintain, test, and extend.

---

# Future Improvements

Potential future additions

- Progress bar during import
- Batch Groom import
- Multiple Geometry Nodes presets
- Optional material assignment
- Width attribute import
- Vertex color import
- Curve ID attribute
- Automatic asset library registration
- Import options dialog
- Support for future Unreal Groom metadata

---
