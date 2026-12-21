# Schema Ontology Clarification

Source: https://chatgpt.com/share/6a77e646-fe40-83ea-9b9b-85eac3fdffbb
Date: 
Linked from: https://wiki.opensourceecology.org/wiki/Iconic_CAD_Ontology_and_Taxonomy

## Question

Is this an accurate example or definition of schema ontology? Schema Ontology

We create libraries or collections of each of the following assets. The nature of the product, and its level of assembly - determine which of these assets will be present in a given library. A given library may organize these such that schemas may be simple or compound - where a compound schema may include more than one atomic asset.

- **CAD models** (FreeCAD native format in the OSE case) - the design itself is a start.
- **Icons** - the icon is the second main part. Icons are visual representations used for diagrams, drag-and-drop objects, and other items. Icons can represent modules, parts, and other assets. Icons may be fed into [vBOMs](https://wiki.opensourceecology.org/wiki/VBOM "VBOM")
- [**Construction Documents**](https://wiki.opensourceecology.org/wiki/Construction_Documents "Construction Documents") - 16 of them including open source reference engineering.
- **[[Open Source Reference Engineering** - set of assets that provide full engineering, across all disciplines, referencing all known standards, and compiled into a coherent package.
- **Fabrication drawings** - technical drawings typically showing 3 orthographic and 1 isometric view - with key dimensions enabling the user to build the thing. The schema defines instructions for whch are the critical dimensions and views of an artifact - that must be displayed to provide a complete definition of an artifact. Dimensions should be as easy to parse as possible, with sufficient views and hidden lines to make build information transparent.
- **Quality control points** - notes and arrows that are used on fabrication drawings that show critical points that must be present for quality control and dimensional specifications.
- **Detailed build procedures** - step-by-step procedures can be derived from the design based on logic and based on industry-standard build techniques.
- **FEA and Calculations** - [Finite Element Analysis](https://wiki.opensourceecology.org/wiki/Finite_Element_Analysis "Finite Element Analysis"), various AI analysis, calculations, and engineering.
- **Build Instructions** - A-Z instructions as if writing for a novice who can handle tools, but has no knowledge of build order.
- **BOMS** - detailed part list including number, description, 3 sourcing links, and cost. Cost should be summed for modules. For parts and materials,
- **Cheatsheets** - schemas derived from cut list, parts, tools needed, and overview of build process presented in an easy-to-understand way
- **Language Agnostic Instructionals** - schemas that produce IKEA-style build instructions
- **Tools** - individaul tools, blades
- **Parts and materials** - parts and materials that go into builds, with links to sourcing
- **vBOM** - visual bill of materials. These could be imlemented as icons - but with hyperlinks - so that any designed can be converted into sourcing informaiton. See [vBOM](https://wiki.opensourceecology.org/wiki/VBOM "VBOM")

## ChatGPT

It is **conceptually close, but not technically precise as a definition of an ontology**. What you have mostly describes an **asset taxonomy/library plus schemas for particular asset types**. An ontology would additionally define the **types of things, their properties, and the relationships and constraints connecting them**. In formal ontology languages such as OWL, the core model consists of classes, properties, individuals, and axioms; that relational structure is what distinguishes an ontology from a catalog of asset types. ([W3C](https://www.w3.org/TR/owl-overview/?utm_source=chatgpt.com))

A useful distinction for your OSE context is:

| Concept | What it defines | OSE example |
|---|---|---|
| **Ontology** | What kinds of things exist and how they relate | `Machine`, `Module`, `Part`, `CADModel`, `FabricationDrawing`, `BOM`, `Tool`; `Module partOf Machine`; `Drawing describes Part`; `Part requires Tool` |
| **Schema** | The expected structure of information about one of those things | A BOM must contain `part number`, `description`, `quantity`, `supplier`, `cost`; a fabrication drawing requires particular views/dimensions |
| **Asset / instance** | A particular real item conforming to the ontology/schema | The actual FreeCAD file for the Seed Eco-Home wall module; its actual BOM |
| **Library** | A collection of those assets | All FreeCAD models, drawings, BOMs, icons, etc. for OSE machines |

That distinction is consistent with the W3C conception of an ontology: classes define categories, individuals are members of those classes, and properties express relationships among individuals or between individuals and data values. ([W3C](https://www.w3.org/TR/owl-guide/?utm_source=chatgpt.com))

### Where your current version becomes an ontology

Your list actually contains the beginnings of a good ontology. For example, you implicitly have classes such as:

`Artifact`  
→ `DesignArtifact`  
→ `CADModel`  
→ `Drawing`  
→ `FabricationDrawing`  

`DocumentationArtifact`  
→ `ConstructionDocument`  
→ `BuildInstruction`  
→ `Cheatsheet`  
→ `LanguageAgnosticInstructional`

`EngineeringArtifact`  
→ `FEAAnalysis`  
→ `EngineeringCalculation`

`PhysicalEntity`  
→ `Machine`  
→ `Module`  
→ `Part`  
→ `Material`  
→ `Tool`

`ProcurementArtifact`  
→ `BOM`  
→ `vBOM`

But the **ontology really emerges once you specify relationships**:

- `CADModel describes Artifact`
- `FabricationDrawing derivedFrom CADModel`
- `FabricationDrawing describes Part`
- `QualityControlPoint annotates FabricationDrawing`
- `BuildProcedure assembles Module`
- `Module partOf Machine`
- `Part partOf Module`
- `BOM enumerates Part`
- `vBOM visualizes BOM`
- `Icon represents Part | Module | Tool | Material`
- `FEAAnalysis validates Design`
- `BuildInstruction references Tool`
- `BuildInstruction references Part`
- `ConstructionDocument contains FabricationDrawing`
- `ConstructionDocument contains BOM`

Those statements provide **semantics**, not merely organization. That is why ontology systems can support reasoning—for example, inferring facts that were not explicitly entered based on classes and relationships. ([W3C](https://www.w3.org/TR/owl-guide/?utm_source=chatgpt.com))

One phrase I would specifically change is:

> “a compound schema may include more than one atomic asset.”

That conflates **schema** and **instance/asset**. A schema normally describes a structure; it isn't normally the collection of actual assets. I would instead distinguish **atomic asset types** from **compound artifact packages**.

For example:

**Atomic asset:** one CAD model, one icon, one BOM, one fabrication drawing.

**Compound artifact/package:** a `Part Definition Package` consisting of CAD model + fabrication drawing + QC points + sourcing information.

**Schema:** defines what a valid `Part Definition Package` must contain.

**Ontology:** defines what `Part`, `CADModel`, `FabricationDrawing`, `QCPoint`, etc. mean and how they relate.

So I would rename your section from **“Schema Ontology”** to something like **“Engineering Artifact Ontology and Schemas”** or simply **“OSE Engineering Ontology.”**

A technically tighter introductory definition could be:

:::writing{variant="document" id="43817"}
### Engineering Artifact Ontology and Schemas

The Engineering Artifact Ontology defines the types of assets used to represent, engineer, fabricate, source, assemble, validate, and document a product, together with the relationships among those assets.

Asset types include CAD models, icons, construction documents, fabrication drawings, quality-control points, build procedures, engineering analyses, build instructions, BOMs, vBOMs, cheatsheets, language-agnostic instructions, tools, parts, and materials.

For each asset type, a **schema** defines the information, structure, relationships, and validation requirements needed for a conforming instance. For example, a fabrication-drawing schema may specify the required views, critical dimensions, annotations, and quality-control information, while a BOM schema may specify part number, description, quantity, sourcing information, and cost.

The ontology defines how these asset types relate. For example, a CAD model may describe a part or module; a fabrication drawing may be derived from that model; quality-control points may annotate the drawing; a BOM may enumerate the parts and materials required by a module; a vBOM may provide a visual representation of that BOM; and build instructions may reference the tools, parts, materials, and procedures required to assemble the product.

Assets may be **atomic** or organized into **compound packages**. An atomic asset is one instance of an asset type, such as a CAD model or BOM. A compound package combines multiple related assets according to a defined schema—for example, a complete Part Definition Package containing a CAD model, fabrication drawing, BOM, quality-control specifications, and build procedure.

Libraries contain reusable instances of these assets and packages. The nature and level of assembly of a product determine which asset types and relationships are required.
:::

That framing would let you keep essentially **all of your existing bullet list**, but place it one level below the ontology definition. The bullets become the **classes/types in the ontology**, while the next step is defining their **properties, relationships, inheritance, cardinality, and validation rules**. That would turn the concept from a documentation taxonomy into a genuine machine-readable engineering knowledge model.

## Question

Provide the ontology emerging from the specified relationships. - **ontology really emerges once you specify relationships**:  as above - and give me a 3 sentence description of this ontology.And give me another table showing the concept of ontology schema, asset or instance, and library, using these assets that we are using for a schema.

## ChatGPT

Here is a cleaner formulation you can use directly.

:::writing{variant="document" id="73142"}
## OSE Engineering Artifact Ontology

### 3-Sentence Description

The OSE Engineering Artifact Ontology defines the principal entities used to design, engineer, fabricate, source, assemble, validate, and document a physical product, together with the semantic relationships among those entities. It connects physical entities such as machines, modules, parts, materials, and tools with informational assets such as CAD models, fabrication drawings, BOMs, engineering analyses, quality-control specifications, and build instructions. The ontology provides the conceptual structure from which schemas can define the required contents, properties, relationships, and validation rules for reusable engineering assets and compound documentation packages.

## Ontology Emerging from the Relationships

### Core Entity Classes

| Ontology Class | Subclasses / Examples | Meaning |
|---|---|---|
| **PhysicalEntity** | Machine, Module, Part, Material, Tool | A physical object or resource involved in a build |
| **Machine** | Tractor, Power Cube, 3D Printer | A complete functional product or system |
| **Module** | Frame Module, Power Module, Wheel Module | A functional subdivision of a machine |
| **Part** | Bracket, Shaft, Plate, Bearing | A discrete component used within a module or machine |
| **Material** | Steel plate, tubing, lumber, fasteners | Material consumed or incorporated into a build |
| **Tool** | Welder, drill, saw, blade, fixture | Equipment used to fabricate or assemble physical entities |
| **EngineeringArtifact** | CAD Model, Drawing, Calculation, FEA Analysis | An information asset defining or validating engineering |
| **CADModel** | Part Model, Module Model, Assembly Model | Digital geometric representation of a physical entity |
| **Drawing** | Fabrication Drawing, Assembly Drawing | Graphical engineering definition |
| **FabricationDrawing** | Plate drawing, weldment drawing, machined-part drawing | Drawing containing information needed to fabricate an artifact |
| **EngineeringAnalysis** | FEA, calculations, AI-assisted analysis | Analysis used to evaluate or validate a design |
| **DocumentationArtifact** | Build Instruction, Construction Document, Cheatsheet | Information intended to communicate how a product is produced or used |
| **ConstructionDocument** | Engineering package, reference engineering set | Collection of engineering and construction information |
| **BuildProcedure** | Welding procedure, assembly sequence | Detailed procedure defining how work is performed |
| **BuildInstruction** | A-Z build manual | Ordered instructions for constructing or assembling an artifact |
| **LanguageAgnosticInstructional** | IKEA-style instruction set | Primarily graphical assembly or fabrication instruction |
| **Cheatsheet** | Build overview, cut-list summary | Condensed reference information for a build |
| **QualityControlArtifact** | QC Point, inspection requirement | Specification describing what must be verified |
| **QualityControlPoint** | Critical dimension, weld inspection, alignment check | Individual verification requirement attached to an artifact or process |
| **ProcurementArtifact** | BOM, vBOM, sourcing record | Information defining required parts, materials, quantities, sources, and costs |
| **BOM** | Part BOM, Module BOM, Machine BOM | Structured list of required components and materials |
| **vBOM** | Icon-based BOM, interactive BOM | Visual representation of a BOM linked to component and sourcing information |
| **VisualRepresentation** | Icon, diagram symbol | Reusable visual representation of an ontology entity |
| **Icon** | Part icon, module icon, tool icon | Visual symbol representing another entity |

---

## Primary Ontological Relationships

The ontology can be expressed as subject → relationship → object statements.

### Product Structure

| Subject | Relationship | Object |
|---|---|---|
| Machine | **hasModule** | Module |
| Module | **partOf** | Machine |
| Module | **hasPart** | Part |
| Part | **partOf** | Module |
| Machine | **hasPart** | Part |
| Part | **usesMaterial** | Material |
| Module | **usesMaterial** | Material |
| Machine | **usesMaterial** | Material |

These relationships establish the physical product hierarchy:

**Machine → Module → Part → Material**

A machine may contain many modules; a module may contain many parts; parts may consume or consist of materials.

### Design Representation

| Subject | Relationship | Object |
|---|---|---|
| CADModel | **describes** | Machine |
| CADModel | **describes** | Module |
| CADModel | **describes** | Part |
| AssemblyCADModel | **containsModelOf** | Module / Part |
| Icon | **represents** | Machine |
| Icon | **represents** | Module |
| Icon | **represents** | Part |
| Icon | **represents** | Tool |
| Icon | **represents** | Material |

A physical entity can therefore have multiple representations. The same Part, for example, may be represented by a CAD model, fabrication drawing, icon, and vBOM entry.

### Fabrication Documentation

| Subject | Relationship | Object |
|---|---|---|
| FabricationDrawing | **describes** | Part |
| FabricationDrawing | **describes** | Module |
| FabricationDrawing | **derivedFrom** | CADModel |
| FabricationDrawing | **specifiesDimensionOf** | PhysicalEntity |
| FabricationDrawing | **specifiesFabricationOf** | PhysicalEntity |
| QualityControlPoint | **annotates** | FabricationDrawing |
| QualityControlPoint | **verifies** | Part |
| QualityControlPoint | **verifies** | Module |
| QualityControlPoint | **specifiesToleranceFor** | Dimension / Feature |

This establishes a chain such as:

**CAD Model → Fabrication Drawing → QC Point → Physical Artifact**

### Engineering and Validation

| Subject | Relationship | Object |
|---|---|---|
| EngineeringAnalysis | **analyzes** | CADModel |
| EngineeringAnalysis | **analyzes** | PhysicalEntity |
| FEAAnalysis | **evaluates** | Part / Module / Machine |
| EngineeringCalculation | **supportsDesignOf** | PhysicalEntity |
| EngineeringAnalysis | **validates** | Design |
| EngineeringAnalysis | **referencesStandard** | Engineering Standard |
| ConstructionDocument | **referencesStandard** | Engineering Standard |

This allows engineering evidence to be explicitly connected to the item it supports or validates.

### BOM and Procurement Relationships

| Subject | Relationship | Object |
|---|---|---|
| BOM | **enumerates** | Part |
| BOM | **enumerates** | Material |
| BOM | **belongsTo** | Machine / Module |
| BOMEntry | **specifiesQuantityOf** | Part / Material |
| BOMEntry | **specifiesCostOf** | Part / Material |
| BOMEntry | **specifiesSourceFor** | Part / Material |
| vBOM | **visualizes** | BOM |
| vBOMEntry | **represents** | BOMEntry |
| vBOMEntry | **usesIcon** | Icon |
| vBOMEntry | **linksTo** | SourcingInformation |

This produces the procurement chain:

**Machine / Module → BOM → BOM Entry → Part or Material → Supplier / Cost**

and its visual equivalent:

**vBOM → Icon → Part / Material → Sourcing Information**

### Build and Assembly Relationships

| Subject | Relationship | Object |
|---|---|---|
| BuildProcedure | **fabricates** | Part |
| BuildProcedure | **assembles** | Module |
| BuildProcedure | **assembles** | Machine |
| BuildProcedure | **requiresTool** | Tool |
| BuildProcedure | **requiresPart** | Part |
| BuildProcedure | **requiresMaterial** | Material |
| BuildInstruction | **documents** | BuildProcedure |
| BuildInstruction | **references** | Part |
| BuildInstruction | **references** | Material |
| BuildInstruction | **references** | Tool |
| BuildInstruction | **references** | FabricationDrawing |
| LanguageAgnosticInstructional | **visualizes** | BuildProcedure |
| LanguageAgnosticInstructional | **usesIcon** | Icon |

A build process can therefore be represented as:

**Build Instruction → Build Procedure → Parts + Materials + Tools → Assembled Artifact**

### Documentation Relationships

| Subject | Relationship | Object |
|---|---|---|
| ConstructionDocument | **contains** | CADModel |
| ConstructionDocument | **contains** | FabricationDrawing |
| ConstructionDocument | **contains** | BOM |
| ConstructionDocument | **contains** | EngineeringAnalysis |
| ConstructionDocument | **contains** | QualityControlPoint |
| ConstructionDocument | **contains** | BuildInstruction |
| Cheatsheet | **summarizes** | BOM |
| Cheatsheet | **summarizes** | BuildProcedure |
| Cheatsheet | **lists** | Tool |
| Cheatsheet | **lists** | Part / Material |

A Construction Document can therefore be treated as a **compound engineering package** whose constituent assets retain their individual identities and relationships.

---

## Simplified Ontology Graph

The major relationships can be summarized as:

**Machine**  
→ hasModule → **Module**  
→ hasPart → **Part**  
→ usesMaterial → **Material**

**CAD Model**  
→ describes → Machine / Module / Part  
→ sourceFor → **Fabrication Drawing**

**Fabrication Drawing**  
→ describes → Part / Module  
→ annotatedBy → **Quality Control Point**

**Engineering Analysis / FEA / Calculations**  
→ analyzes / validates → CAD Model / Part / Module / Machine

**BOM**  
→ enumerates → Parts / Materials  
→ belongsTo → Machine / Module

**vBOM**  
→ visualizes → BOM  
→ uses → Icons  
→ linksTo → Sourcing Information

**Build Procedure**  
→ fabricates / assembles → Part / Module / Machine  
→ requires → Parts / Materials / Tools

**Build Instruction**  
→ documents → Build Procedure  
→ references → Drawings / Parts / Materials / Tools

**Language-Agnostic Instructional**  
→ visualizes → Build Procedure  
→ uses → Icons

**Construction Document**  
→ contains → Drawings + BOMs + Analyses + QC + Build Instructions

**Cheatsheet**  
→ summarizes → BOM + Build Procedure + Tools + Parts

---

# Ontology, Schema, Asset/Instance, and Library

The four concepts describe different levels of the same engineering-information system.

| Concept | Definition | Example Using OSE Assets |
|---|---|---|
| **Ontology** | Defines the kinds of entities that exist in the engineering domain and the semantic relationships among them. | Defines that `Machine`, `Module`, `Part`, `Material`, `Tool`, `CADModel`, `FabricationDrawing`, `BOM`, `vBOM`, `BuildInstruction`, and `QualityControlPoint` are different entity types. It also defines relationships such as `Module partOf Machine`, `CADModel describes Part`, `BOM enumerates Part`, and `BuildProcedure requiresTool Tool`. |
| **Schema** | Defines the required structure, fields, relationships, constraints, and validation rules for a particular kind of asset or package. | A **Fabrication Drawing Schema** may require 3 orthographic views, 1 isometric view, critical dimensions, tolerances, material specification, and QC points. A **BOM Schema** may require part number, description, quantity, three sourcing links, unit cost, and total cost. |
| **Asset / Instance** | A concrete item created according to a schema and representing something defined by the ontology. | `Power-Cube-Frame.FCStd` is a specific CAD-model asset. `Power-Cube-Frame-Fab-Drawing.pdf` is a particular fabrication drawing. `Power-Cube-BOM.csv` is a particular BOM. Each is an instance of an asset type defined in the ontology and structured according to its corresponding schema. |
| **Library** | An organized collection of reusable assets and instances, normally classified according to the ontology and validated against appropriate schemas. | The **OSE Power Cube Library** could contain its CAD models, icons, fabrication drawings, BOMs, vBOMs, engineering calculations, QC points, construction documents, build procedures, build instructions, tools, parts, and materials. |

A useful shorthand is:

**Ontology = what things are and how they relate.**  
**Schema = what information each kind of thing must contain.**  
**Asset / Instance = an actual implementation of that schema.**  
**Library = an organized collection of those instances.**

For example:

**Ontology:** `FabricationDrawing describes Part`  
↓  
**Schema:** every FabricationDrawing must contain specified views, dimensions, material, tolerances, and QC information  
↓  
**Instance:** `CEB-Press-Shaft-Fabrication-Drawing-001`  
↓  
**Library:** all validated CEB Press fabrication drawings

The same pattern applies across the entire OSE engineering information system.
:::

This structure makes an important distinction: the **ontology supplies the semantic graph**, while the individual schemas can be designed directly from that graph and used to validate the actual engineering assets.

## Question

Give me raw WikiText in code block format for what you just described.

## ChatGPT

```wikitext
= OSE Engineering Artifact Ontology =

== 3-Sentence Description ==

The '''OSE Engineering Artifact Ontology''' defines the principal entities used to design, engineer, fabricate, source, assemble, validate, and document a physical product, together with the semantic relationships among those entities.

It connects physical entities such as machines, modules, parts, materials, and tools with informational assets such as CAD models, fabrication drawings, BOMs, engineering analyses, quality-control specifications, and build instructions.

The ontology provides the conceptual structure from which schemas can define the required contents, properties, relationships, and validation rules for reusable engineering assets and compound documentation packages.


= Ontology Emerging from the Relationships =

== Core Entity Classes ==

{| class="wikitable"
! Ontology Class
! Subclasses / Examples
! Meaning
|-
| '''PhysicalEntity'''
| Machine, Module, Part, Material, Tool
| A physical object or resource involved in a build
|-
| '''Machine'''
| Tractor, Power Cube, 3D Printer
| A complete functional product or system
|-
| '''Module'''
| Frame Module, Power Module, Wheel Module
| A functional subdivision of a machine
|-
| '''Part'''
| Bracket, Shaft, Plate, Bearing
| A discrete component used within a module or machine
|-
| '''Material'''
| Steel plate, tubing, lumber, fasteners
| Material consumed or incorporated into a build
|-
| '''Tool'''
| Welder, drill, saw, blade, fixture
| Equipment used to fabricate or assemble physical entities
|-
| '''EngineeringArtifact'''
| CAD Model, Drawing, Calculation, FEA Analysis
| An information asset defining or validating engineering
|-
| '''CADModel'''
| Part Model, Module Model, Assembly Model
| Digital geometric representation of a physical entity
|-
| '''Drawing'''
| Fabrication Drawing, Assembly Drawing
| Graphical engineering definition
|-
| '''FabricationDrawing'''
| Plate drawing, weldment drawing, machined-part drawing
| Drawing containing information needed to fabricate an artifact
|-
| '''EngineeringAnalysis'''
| FEA, calculations, AI-assisted analysis
| Analysis used to evaluate or validate a design
|-
| '''DocumentationArtifact'''
| Build Instruction, Construction Document, Cheatsheet
| Information intended to communicate how a product is produced or used
|-
| '''ConstructionDocument'''
| Engineering package, reference engineering set
| Collection of engineering and construction information
|-
| '''BuildProcedure'''
| Welding procedure, assembly sequence
| Detailed procedure defining how work is performed
|-
| '''BuildInstruction'''
| A-Z build manual
| Ordered instructions for constructing or assembling an artifact
|-
| '''LanguageAgnosticInstructional'''
| IKEA-style instruction set
| Primarily graphical assembly or fabrication instruction
|-
| '''Cheatsheet'''
| Build overview, cut-list summary
| Condensed reference information for a build
|-
| '''QualityControlArtifact'''
| QC Point, inspection requirement
| Specification describing what must be verified
|-
| '''QualityControlPoint'''
| Critical dimension, weld inspection, alignment check
| Individual verification requirement attached to an artifact or process
|-
| '''ProcurementArtifact'''
| BOM, vBOM, sourcing record
| Information defining required parts, materials, quantities, sources, and costs
|-
| '''BOM'''
| Part BOM, Module BOM, Machine BOM
| Structured list of required components and materials
|-
| '''vBOM'''
| Icon-based BOM, interactive BOM
| Visual representation of a BOM linked to component and sourcing information
|-
| '''VisualRepresentation'''
| Icon, diagram symbol
| Reusable visual representation of an ontology entity
|-
| '''Icon'''
| Part icon, module icon, tool icon
| Visual symbol representing another entity
|}


== Primary Ontological Relationships ==

The ontology can be expressed as '''subject → relationship → object''' statements.


=== Product Structure ===

{| class="wikitable"
! Subject
! Relationship
! Object
|-
| Machine
| '''hasModule'''
| Module
|-
| Module
| '''partOf'''
| Machine
|-
| Module
| '''hasPart'''
| Part
|-
| Part
| '''partOf'''
| Module
|-
| Machine
| '''hasPart'''
| Part
|-
| Part
| '''usesMaterial'''
| Material
|-
| Module
| '''usesMaterial'''
| Material
|-
| Machine
| '''usesMaterial'''
| Material
|}

These relationships establish the physical product hierarchy:

<pre>
Machine → Module → Part → Material
</pre>

A machine may contain many modules; a module may contain many parts; parts may consume or consist of materials.


=== Design Representation ===

{| class="wikitable"
! Subject
! Relationship
! Object
|-
| CADModel
| '''describes'''
| Machine
|-
| CADModel
| '''describes'''
| Module
|-
| CADModel
| '''describes'''
| Part
|-
| AssemblyCADModel
| '''containsModelOf'''
| Module / Part
|-
| Icon
| '''represents'''
| Machine
|-
| Icon
| '''represents'''
| Module
|-
| Icon
| '''represents'''
| Part
|-
| Icon
| '''represents'''
| Tool
|-
| Icon
| '''represents'''
| Material
|}

A physical entity can therefore have multiple representations. The same Part, for example, may be represented by a CAD model, fabrication drawing, icon, and vBOM entry.


=== Fabrication Documentation ===

{| class="wikitable"
! Subject
! Relationship
! Object
|-
| FabricationDrawing
| '''describes'''
| Part
|-
| FabricationDrawing
| '''describes'''
| Module
|-
| FabricationDrawing
| '''derivedFrom'''
| CADModel
|-
| FabricationDrawing
| '''specifiesDimensionOf'''
| PhysicalEntity
|-
| FabricationDrawing
| '''specifiesFabricationOf'''
| PhysicalEntity
|-
| QualityControlPoint
| '''annotates'''
| FabricationDrawing
|-
| QualityControlPoint
| '''verifies'''
| Part
|-
| QualityControlPoint
| '''verifies'''
| Module
|-
| QualityControlPoint
| '''specifiesToleranceFor'''
| Dimension / Feature
|}

This establishes a chain such as:

<pre>
CAD Model → Fabrication Drawing → QC Point → Physical Artifact
</pre>


=== Engineering and Validation ===

{| class="wikitable"
! Subject
! Relationship
! Object
|-
| EngineeringAnalysis
| '''analyzes'''
| CADModel
|-
| EngineeringAnalysis
| '''analyzes'''
| PhysicalEntity
|-
| FEAAnalysis
| '''evaluates'''
| Part / Module / Machine
|-
| EngineeringCalculation
| '''supportsDesignOf'''
| PhysicalEntity
|-
| EngineeringAnalysis
| '''validates'''
| Design
|-
| EngineeringAnalysis
| '''referencesStandard'''
| Engineering Standard
|-
| ConstructionDocument
| '''referencesStandard'''
| Engineering Standard
|}

This allows engineering evidence to be explicitly connected to the item it supports or validates.


=== BOM and Procurement Relationships ===

{| class="wikitable"
! Subject
! Relationship
! Object
|-
| BOM
| '''enumerates'''
| Part
|-
| BOM
| '''enumerates'''
| Material
|-
| BOM
| '''belongsTo'''
| Machine / Module
|-
| BOMEntry
| '''specifiesQuantityOf'''
| Part / Material
|-
| BOMEntry
| '''specifiesCostOf'''
| Part / Material
|-
| BOMEntry
| '''specifiesSourceFor'''
| Part / Material
|-
| vBOM
| '''visualizes'''
| BOM
|-
| vBOMEntry
| '''represents'''
| BOMEntry
|-
| vBOMEntry
| '''usesIcon'''
| Icon
|-
| vBOMEntry
| '''linksTo'''
| SourcingInformation
|}

This produces the procurement chain:

<pre>
Machine / Module → BOM → BOM Entry → Part or Material → Supplier / Cost
</pre>

and its visual equivalent:

<pre>
vBOM → Icon → Part / Material → Sourcing Information
</pre>


=== Build and Assembly Relationships ===

{| class="wikitable"
! Subject
! Relationship
! Object
|-
| BuildProcedure
| '''fabricates'''
| Part
|-
| BuildProcedure
| '''assembles'''
| Module
|-
| BuildProcedure
| '''assembles'''
| Machine
|-
| BuildProcedure
| '''requiresTool'''
| Tool
|-
| BuildProcedure
| '''requiresPart'''
| Part
|-
| BuildProcedure
| '''requiresMaterial'''
| Material
|-
| BuildInstruction
| '''documents'''
| BuildProcedure
|-
| BuildInstruction
| '''references'''
| Part
|-
| BuildInstruction
| '''references'''
| Material
|-
| BuildInstruction
| '''references'''
| Tool
|-
| BuildInstruction
| '''references'''
| FabricationDrawing
|-
| LanguageAgnosticInstructional
| '''visualizes'''
| BuildProcedure
|-
| LanguageAgnosticInstructional
| '''usesIcon'''
| Icon
|}

A build process can therefore be represented as:

<pre>
Build Instruction → Build Procedure → Parts + Materials + Tools → Assembled Artifact
</pre>


=== Documentation Relationships ===

{| class="wikitable"
! Subject
! Relationship
! Object
|-
| ConstructionDocument
| '''contains'''
| CADModel
|-
| ConstructionDocument
| '''contains'''
| FabricationDrawing
|-
| ConstructionDocument
| '''contains'''
| BOM
|-
| ConstructionDocument
| '''contains'''
| EngineeringAnalysis
|-
| ConstructionDocument
| '''contains'''
| QualityControlPoint
|-
| ConstructionDocument
| '''contains'''
| BuildInstruction
|-
| Cheatsheet
| '''summarizes'''
| BOM
|-
| Cheatsheet
| '''summarizes'''
| BuildProcedure
|-
| Cheatsheet
| '''lists'''
| Tool
|-
| Cheatsheet
| '''lists'''
| Part / Material
|}

A Construction Document can therefore be treated as a '''compound engineering package''' whose constituent assets retain their individual identities and relationships.


= Simplified Ontology Graph =

The major relationships can be summarized as:

<pre>
Machine
  → hasModule → Module
  → hasPart → Part
  → usesMaterial → Material

CAD Model
  → describes → Machine / Module / Part
  → sourceFor → Fabrication Drawing

Fabrication Drawing
  → describes → Part / Module
  → annotatedBy → Quality Control Point

Engineering Analysis / FEA / Calculations
  → analyzes / validates → CAD Model / Part / Module / Machine

BOM
  → enumerates → Parts / Materials
  → belongsTo → Machine / Module

vBOM
  → visualizes → BOM
  → uses → Icons
  → linksTo → Sourcing Information

Build Procedure
  → fabricates / assembles → Part / Module / Machine
  → requires → Parts / Materials / Tools

Build Instruction
  → documents → Build Procedure
  → references → Drawings / Parts / Materials / Tools

Language-Agnostic Instructional
  → visualizes → Build Procedure
  → uses → Icons

Construction Document
  → contains → Drawings + BOMs + Analyses + QC + Build Instructions

Cheatsheet
  → summarizes → BOM + Build Procedure + Tools + Parts
</pre>


= Ontology, Schema, Asset/Instance, and Library =

The four concepts describe different levels of the same engineering-information system.

{| class="wikitable"
! Concept
! Definition
! Example Using OSE Assets
|-
| '''Ontology'''
| Defines the kinds of entities that exist in the engineering domain and the semantic relationships among them.
| Defines that Machine, Module, Part, Material, Tool, CADModel, FabricationDrawing, BOM, vBOM, BuildInstruction, and QualityControlPoint are different entity types. It also defines relationships such as ''Module partOf Machine'', ''CADModel describes Part'', ''BOM enumerates Part'', and ''BuildProcedure requiresTool Tool''.
|-
| '''Schema'''
| Defines the required structure, fields, relationships, constraints, and validation rules for a particular kind of asset or package.
| A '''Fabrication Drawing Schema''' may require 3 orthographic views, 1 isometric view, critical dimensions, tolerances, material specification, and QC points. A '''BOM Schema''' may require part number, description, quantity, three sourcing links, unit cost, and total cost.
|-
| '''Asset / Instance'''
| A concrete item created according to a schema and representing something defined by the ontology.
| <code>Power-Cube-Frame.FCStd</code> is a specific CAD-model asset. <code>Power-Cube-Frame-Fab-Drawing.pdf</code> is a particular fabrication drawing. <code>Power-Cube-BOM.csv</code> is a particular BOM. Each is an instance of an asset type defined in the ontology and structured according to its corresponding schema.
|-
| '''Library'''
| An organized collection of reusable assets and instances, normally classified according to the ontology and validated against appropriate schemas.
| The '''OSE Power Cube Library''' could contain its CAD models, icons, fabrication drawings, BOMs, vBOMs, engineering calculations, QC points, construction documents, build procedures, build instructions, tools, parts, and materials.
|}


== Shorthand Definition ==

'''Ontology''' = what things are and how they relate.

'''Schema''' = what information each kind of thing must contain.

'''Asset / Instance''' = an actual implementation of that schema.

'''Library''' = an organized collection of those instances.


== Example ==

'''Ontology:'''

<pre>
FabricationDrawing describes Part
</pre>

↓

'''Schema:'''

Every FabricationDrawing must contain specified views, dimensions, material, tolerances, and QC information.

↓

'''Instance:'''

<pre>
CEB-Press-Shaft-Fabrication-Drawing-001
</pre>

↓

'''Library:'''

All validated CEB Press fabrication drawings.

The same pattern applies across the entire OSE engineering information system.
```

## Question

can i say The '''OSE Engineering Artifact Ontology''' defines the principal entities used to design, engineer, fabricate, source, assemble, validate, and document a physical product, together with the semantic relationships among those entities.

The ontology provides the conceptual structure for designing and building things. - answer in a few words

## ChatGPT

Yes. That’s accurate and clear.
