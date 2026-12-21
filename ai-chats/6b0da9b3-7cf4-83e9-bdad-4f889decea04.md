# Joring 2 - Schema review

Source: https://chatgpt.com/share/6b0da9b3-7cf4-83e9-bdad-4f889decea04
Date: November 30, 2026
Linked from: https://wiki.opensourceecology.org/wiki/Iconic_CAD_on_Joring

## Question

I'm Marcin Jakubowski, and this is part 2 of 4 of my Iconic CAD starting map for the ICHL-015 Wall Framing pilot with Curious Builder. This part covers the first six schemas: 1 Parametric CAD Geometry, 2 Connections and Connectors, 3 Semantics and Design Rationale, 4 Bill of Materials, 5 Build Instructions, 6 Fabrication Drawings.

First, read the iconic-cad-starting-map.md file I uploaded. Tell me in one line that you've picked up where Step 1 left off, including the wall configuration I chose. If no file is attached, ask me for it. If I don't have it, carry on and note that Step 1 is missing. Then read the ose-icad-schemas section of https://wiki.opensourceecology.org/wiki/Iconic_CAD_Lead_Announcement and the matching sections of https://wiki.opensourceecology.org/wiki/Iconic_CAD_Schemas. If you can't open them, ask me to paste them.

Tell me in two sentences what this part covers: about 20 minutes, six schemas, a few questions each, and I can say "skip" or "pause" any time.

How to interview me:
- Take the schemas in order. For each one, first show me in two lines the deliverable and the proposed check from the Lead Announcement, then ask whether that is right for the wall module or what I would change.
- Then ask, one question at a time:
  a. What the reference instance for ICHL-015 contains, specifically, for the configuration I chose.
  b. The output format and file names (for example CSV, PDF or SVG, a Python compiler), and where it lives on the wiki or in the repository.
  c. Where in the Seed Eco-Home 4 material Jack finds the source for it, and anything he should not trust there.
  d. The check that proves it is right, and one mistake I have seen or expect in this kind of output.
  e. Which other schemas it depends on or feeds.
- Use numbered options where they help. Keep each schema to about three minutes. If I give a long answer, capture it and move on.
- Keep the line between schemas clear: geometry describes form, connections describe how a joint is made, interfaces describe what adjoining parts must satisfy. If my answer drifts into another schema, note it there and tell me.
- Don't build anything yet. If you spot a gap or a conflict the team should see, add it to a section called "First impressions for the team" and say so in one line.

After schema 3 and after schema 6, give me a short summary and ask if it's right.

When we finish:
1. Add to the map under the heading "Step 2: Schemas 1 to 6," with today's date. Use one table: schema, reference instance, format and file names, source material, check, known failure, depends on. Keep "First impressions for the team" as its own section and update the parking lot.
2. Give me the full updated iconic-cad-starting-map.md as a downloadable file, and also as one markdown block.
3. Tell me Step 2 is done. Tell me to download the file, start a new chat in this Project, upload it and paste Step 3 from the lesson. Then wait.

## ChatGPT

### Schema 1 — Parametric CAD Geometry

**Deliverable:** Member identities, dimensions, placements, and allowed variations; a regenerated CAD model.  
**Proposed check:** Verify units, geometry, and part count against an independently specified fixture. ([Lead Announcement](https://wiki.opensourceecology.org/wiki/Iconic_CAD_Lead_Announcement))

Is that right for the wall module, or what would you change?

## Question

The deliverable is a compiled CAD model along with a schema for the CAD and a compiler for that CAD to generate the CAD model. The proposed check is to verify units, geometry, and parts and interference against physical intuition

## Question

And against known industry standards for wall construction such as a wall unit has a bottom plate, top plate, and studs.

## ChatGPT

Added: check the geometry and parts, including interference, against physical intuition and known wall-construction standards—for example, a wall unit includes a bottom plate, top plate, and studs.

**1. What should the ICHL-015 reference instance contain for your chosen wall configuration—OC24, with OC16 as a supported alternative?**

## Question

OC 24. It doesn't really matter because sixteen, twelve, twenty-four are all parameters. The compiler must generate these

## Question

What next?

## ChatGPT

Next is the file format, names, and location for the CAD schema, compiler, and generated model. After that, I’ll ask where Jack should find the source material in Seed Eco-Home 4.

## Question

Go ahead.

## Question

What is going on here? Are you stuck? Should I set it to higher logic level?

## ChatGPT

I’m not stuck, and you don’t need to change the logic level. I took “Go ahead” to mean use Step 1’s file conventions and continue, but I should have made that transition clear. We’re on Schema 1’s source-material question now; the file format remains marked undecided.

## Question

The answer regarding your question is on the Iconic CAD schemas page

## Question

Up to answer directly, the schema is a text file compiler is Python, and output is FreeCAD or SVG or other graphics depending on what the content is, using standard formats. Next question, please

## Question

Only thing I have seen is that people don't know whether to put the studs on edge versus flat. But beyond that, this should be obvious from the existing documentation. Possible errors are studs not aligned to the edges, not measured at the proper on-center distance, or absence of OSB or OSB on the wrong side or bad fastener schedule, wrong fasteners

## Question

Fasteners are not until step two, so that's irrelevant for the geometry itself

## Question

yes

## Question

It should specify the connectors, whether they are screws or nails, the connections from the studs to the bottom and top plates and connections from the OSB to the studs. The quantity, locations, and installation rules must be included, and those can be obtained from industry standards such as codes or standards

## Question

We already answered this question in the last session. However the distinction should be made with whether this is a schema, compiler, or validator with all the other tags and formats starting with ICHL dash 015 dash variant dash name of author maybe dash schema dash compiler dash validator. And they should live on the page called ICHL dash 015, the reference registry page.

## Question

The registry page has all the schemas compiler's validators in the gallery as last time.

## Question

The evidence location for question three is as before: the evidence is under the third column on the registry, which is called reference information

## Question

Also, to check that the connection schedule is right, you must simply look at codes for standards, but you can start with standard values and then adapt for seismic, high wind, and other conditions. The mistakes I've seen are using unoptimized fasteners such as using treated or exterior nails for interior modules, or using smooth instead of ring shank, where we should always use ring shank. And we expect people not to put either enough or miss some because they haven't been specified in the CAD or people didn't follow directions

## Question

no

## Question

The decisions follow industry standards for structure and function. However, there are open source ecology adaptations which are found in OSE design guides or just the CAD models themselves where decisions have been made for particular reasons. So a person would have to extract that. For example, the main thing is for foot-wide modules, determined by the width of OSB and the ability of one person to carry them easily. So you have to simply look for a practical reason that meets OSE specifications such as low-cost modularity, human buildability, repairability, etc. All the values that OSE has. And the design rationale would make this explicit. The main consideration is are you saving parts, eliminating parts, making minimum cuts, reducing the number of build steps? But that's implicit knowledge. But one can think about that carefully and ask AI to help them decide why the design rationale exists. This could be iterated many times over. So initial cut can be trivial. And then as the next person goes through this or the validator goes through, we can add explicit design rationale content

## Question

People having no clue why something's designed a certain way, the solution to that is asking AI for why do you think that was designed this way? And working with AI to extract that implicit information. The other way is to study OSE specifications carefully and draw a design rationale based on each of those specifications. Some of that is hard, like for example, easy to build. How does a person know that? They have to study that topic. So if they don't know it, that's fine. Other people will contribute and this will get completely worked out with iteration

## Question

And to summarize cluelessness, people have no idea why something is designed that way. And that's doable only by documenting it and repeating it over and over

## Question

Yes, but add integrative design as the number one key, i.e. when we build, we consider, when we design, we design, we consider both the build engineering and design in one. And we also include multi-purpose functionality, fit within a larger product ecology, and part of a whole ecosystem of products. So that's what integrative design is, just like Rocky Mountain Institute. But there's huge subtleties there. That's why I said it's an iterative process

## Question

When you give me the next thinking steps, can you unfold the carrot so that I see what you wrote? Because I always have to click on the carrot the greater than sign in order to unfold the message. Can you unfold it automatically?

## ChatGPT

I can’t control whether the interface expands collapsed sections. I’ll keep the interview prompts and summaries directly visible in my messages. We’re on Schema 4; the BOM deliverable and proposed check are in my last message. Does that fit the wall module?

## Question

Correct.

## Question

Admissible vendor lists and lead time are also important variables. You can check this against - [https://wiki.opensourceecology.org/wiki/How_to_Make_a_BOM](https://wiki.opensourceecology.org/wiki/How_to_Make_a_BOM) - which is The rigorous BOM for initial cut, you can just include the parts and material specifications, quantities, sourcing, and cost details

## Question

y

## Question

Wrong part because they do not, people do not understand the specifications or the subtlety of sourcing. For example, someone will get a smooth nail instead of ring shank nail or a galvanized instead of a regular because they don't know the difference

## Question

The other mistake is to source from expensive vendors. That's why AVL is a critical one at the end of the day. Otherwise people just have random prices from expensive suppliers

## Question

y

## Question

I would add that it has sufficient detail that it does not leave a person to figure out how to do a certain step. For example, do not say snap a chalk line. Say screw in this screw first and this screw there. Wrap the chalk line on that and snap it. So unless someone's an expert, they will not understand the detailed procedures. You have to leave people with detailed instructions including no room for people to make up procedures that are inefficient. Like for example, if we're screwing down something. No, I mean there's many ridiculous examples I could think of. Just don't leave people with the creativity to make up details, especially that they start making jigs to do something when a jig was not called for in a particular step

## Question

Ah, we could also say provide different sets of instructions for different skill levels. So we would say an advanced version, like an advanced version, you don't have to tell people how to snap a chalk line. But for a beginner's version, you would have to tell them step by step. So have different versions based on skill level, tool use, and ability of that person

## Question

That makes it personally adapted instructionals.

## Question

Both screen and print

## Question

These can be different iterations of the same, the print version might be optimized for printing, the screen version might be optimized for viewing.

## Question

As well as optimized for cell phone versus a computer screen.

## Question

y

## Question

I would add that only critical dimensions and relevant dimensions should be shown without duplication so every needed dimension that is practical should be used. Like for example, if you're measuring to the first stud, provide a measurement to the center if you're expecting people to put the stud at the center of the line. So make the measurements agree with the actual build procedure. Don't, for example, put a measurement to the left edge of the middle stud if the person actually wants to locate around the center of that stud. Then format so that the visual representation of the fabrication drawing is visually appealing, not a bunch of AI slop with like arrows too small, arrows crossing, whatever. Make it attractive. That's, and that's why I want the human to put the dimensions in manually so that the drawing is attractive and sensible. Unless AI can do that completely, which it can for simple things, but when drawings get complicated, the AI may not be able to place the correct dimensions everywhere. It's something that requires human intervention

## Question

It could also be true that the fabrication drawing should be adapted based on the skill level of the builder. For example, a person who knows the system will understand that OSB is four foot wide, which means you don't really need to put that dimension in there as a regular feature because it would clutter the drawing. So this requires judgment as far as what is needed. And I think adaptation for different levels of skill could also help. Now, that may be in a parking lot as far as the adaptation. We want the core set of drawings to be relevant to everybody

## Question

yes

## Question

y

## ChatGPT

**Step 2 is done.**

[Download the updated map](sandbox:/workspace/scratch/b78351b25597/iconic-cad-starting-map.md) · [Open the saved copy](https://chatgpt.com/library?file_id=libfile_fde3_f-fa0382aa7fb0819181eadf24daaffefe_23a872a69bcc8191a2987f00b30e223c&account_id=personal)

The map now includes the six-schema table, team impressions, and updated parking lot. It also references OSE’s [BOM guide](https://wiki.opensourceecology.org/wiki/How_to_Make_a_BOM) for the initial and rigorous BOM fields. ([wiki.opensourceecology.org](https://wiki.opensourceecology.org/wiki/How_to_Make_a_BOM?utm_source=chatgpt.com))

Start a new chat in this Project, upload the file, and paste Step 3 from the lesson. I’ll wait.

```markdown
# Step 1: What the pilot has to prove

**Date:** November 30, 2026  
**Project:** Curious Builder pilot · ICHL-015 Wall Framing  
**Purpose:** Part 1 of 4: map the outputs and decisions Jack needs to work through the lessons and codify the 11 Iconic CAD schemas. Iconic CAD aims to reduce full-house blueprint generation from about 2,000 hours to about four and help complete the Global Village Construction Set by 2028.

## What success means

The pilot must show that an average contributor with physical intuition, but without prior building experience, can study OSE’s build evidence, find and resolve information gaps, create the required assets, and publish them to the wiki with little or no OSE intervention. The work should teach the contributor to use the method and teach the AI to recognize completeness and gaps. The assets document the Seed Eco-Home and make its building knowledge reusable across roughly 300 modules.

The goal is to make this a normal capability for OSE contributors, especially people doing build work. Build, farm, and shop managers should be able to create modules and publish their own documentation. That capability should expand Marcin’s ability to manage a large team “a thousandfold.” Thousands of contributors may participate; the work should be parallelizable, and more people should join the pilot beyond Jack.

These are gates leading to the April 2027 session.

### Targets and rollout gates

| Target | Intended outcome |
| --- | --- |
| **January 7, 2027** | Deploy a minimum viable tutor and begin testing as soon as possible. Publicity readiness by this date is uncertain; prepare a campaign if feasible and consider multiple testers besides Jack. |
| **By January 31, 2027** | Externalize about 300 modules and produce the complete whole-house build package: roughly 1,000–3,000 pages of detailed instructions, sufficient for a 24–50-person crew to execute a week-long build, plus a way to account for completion. Begin image/video capture with AI processing in parallel, with the camera pointed at the workpiece during construction. |
| **February 2027** | Develop the drag-and-drop assemblers and post-processing. The success mark is the ability to design a whole house and generate a 20–30-page building-code package for a building department, as well as design modules, house subsystems, and villages of multiple homes. |
| **Later development** | Advance quality control toward state-of-the-art AI analysis of uploaded images and video, identifying and flagging errors while work is in progress so problems do not wait until the end to be found. |

## Jack, the team, and the source material

Jack has an engineering background and about ten days of OSE build experience. His construction knowledge is limited, but the expectation is that he can learn rapidly and use physical-systems reasoning to develop practical intuition. That builder-and-engineering perspective is why he is a fit for the pilot.

When the on-site team was asked to divide build material into schemas, the scope overwhelmed them: modular breakdown, physical reasoning, AI taxonomy, project management, schema concepts, all 11 assets, wiki documentation, and registry access. The team was building full-time, leaving only nights and weekends for this work.

The **Seed Eco-Home 4** documentation page is the primary source of truth. SEH1–7 contain relevant wall-design history, but SEH4 is the most complete; the later homes may add details. The material includes about 30,000 photos, full CAD files, and roughly 800 pages of build instructions, spread across the page and linked resources. Some evidence may require searching the SEH4 page or nearby wiki modules. The core challenge is finding and carefully following the evidence across this collection.

Colby’s **November 21 CCT Log** is a parallel-work baseline. Treat the existing work as a basic skeleton for Jack to inspect, verify, and flesh out wherever needed. It demonstrates that contributors can work in parallel and is a reason to involve more people.

## Supported wall and technical boundary

Start from the standard Seed Eco-Home 4 structural wall. It applies across building types. The typical width follows a four-foot OSB sheet, but nonstandard widths are possible for infill modules.

The base module contains:

- One bottom plate, studs, and one top plate; the plates are single, not double.
- OSB on the front as a structural shear panel.
- Fasteners for both the framing and OSB, with their schedules represented in the asset.
- Generic sized studs. Precut versus cut-to-length stud types are outside this model.

Parameters include wall height and width, lumber type (for example 2×4, 2×6, or 2×8), stud on-center spacing, OSB material/thickness, and fastener schedules. OC24 is the starting example; OC16 is another standard option and is relevant for taller structures. Seven-sixteenths-inch OSB is the standard, with other thicknesses or materials possible as distinct parameter choices or module variants. Advanced blocking in different orientations, insulation, electrical/plumbing systems, and metal siding are later iterations; include them here only where their requirements constrain the frame.

This stage prioritizes technically coherent, useful documentation and reasonable parametric assets. Do not set engineering feasibility limits as a substitute for engineering review. Flag feasibility and structural questions for later review. Engineering references, structural and cost checks, parameter validation, and OSE specifications and filters belong in the validation system. The Quality Control Procedures schema remains one of the 11 assets and should document its own inspection checks and evidence.

## Schema–compiler–validator method

Keep the roles distinct:

1. **Schema:** defines the product or document and the information it must contain.
2. **Compiler:** reads the schema and inputs and generates the asset or output.
3. **Validator:** checks the schema, inputs, compiler, or outputs against stated requirements, reports errors or warnings, and supports revision.

For this pilot, validators are the main place to apply engineering references, parameter checks, structural and cost requirements, and OSE specifications and filters. A schema or compiler passing basic software checks does not by itself establish construction correctness. The OSE Filters page describes filters as a way for contributors to evaluate work and validate it themselves.

The 11 asset workstreams are:

1. Parametric CAD Geometry
2. Connections and Connectors
3. Semantics and Design Rationale
4. Bill of Materials (BOM)
5. Build Instructions
6. Fabrication Drawings
7. Construction Cheat Sheets
8. Cut Lists
9. Quality Control Procedures
10. Interface Specifications
11. Parametric Icons

## Deliverables when Jack is done

### ICHL-015 wiki page

The module page should have a MediaWiki gallery of clickable entries for all 11 schemas and their generated outputs. Entries may link to text and Python files, FreeCAD files, SVGs, PDFs, and other appropriate outputs. Preserve the module page’s existing information and make the wiki the complete public entry point.

### Repository

Keep each schema, its Python compiler, its validator or validators, and a copy of its generated output. Use repository history to track iterations; use the wiki page to index and explain the current assets.

### Iconic CAD

At this stage, generate a technically coherent, parameterized individual asset such as a wall module. A contributor should be able to change its supported parameters and regenerate it. Assembling modules into building compositions is the next stage.

### Complete build package

An ultimate compiler should assemble the 11 assets into a novice-usable build package, such as complete build instructions and a construction cheat sheet. The material should be sufficient to reproduce the module, including materials, tools, processes, and design. Format it attractively and coherently for screen viewing and printing, avoid fragmented “computer slop,” and minimize paper use while retaining usability.

## Review and approval

- Marcin is the ultimate reviewer and is aiming to devote about 20 hours per week, roughly four hours per day.
- A person from the building trades may review construction correctness; that reviewer need not study OSE’s source materials to understand the build method.
- Approval means the documentation is usable and sufficient for a person to reproduce the module, including its materials, tools, processes, and designs. Generated outputs and validators should also be inspectable and reproducible.

## OSE Tutor requirements and learning goals

The tutor should teach OSE context and help contributors navigate the wiki using its taxonomy and ontology. It should teach collaborative literacy: contributors are part of a large group building reusable knowledge together.

The guided work should help people:

- Inspect what is already documented and identify missing evidence.
- Find source materials, including information linked from adjacent modules or elsewhere in the wiki.
- Use industry-standard procedures and references where OSE sources do not give the needed detail.
- Resolve gaps, create schemas and assets, run compilers and validators, and publish documentation.
- Apply OSE specifications, goals, vision, mission, critical path, rollout plan, and OSE filters when evaluating their work.
- Contribute in parallel while the tutor and AI track what is complete, what is missing, and what should happen next.

The pilot should teach both people and the AI how to judge completeness. Once someone contributes an asset, the AI should be able to retrieve it, assess it against known principles, and guide contributors to fill the remaining gaps. These procedures can be defined from industry standards, building practice, and product-development methods.

Contributors choose the AI engine they want to use and pay for their token usage. The platform may offer commercial models and, later, self-hosted models when they are scalable. For thousands of users, paid plans and user-funded tokens are the near-term approach.

## Constraints and naming

- **License:** use the OSC license.
- **Tools:** ChatGPT, FreeCAD, GitLab, Inkscape, and other tools are allowed. Prefer open-source alternatives when available.
- **Budget:** keep costs low in line with OSE specifications; no fixed dollar cap was set.
- **File naming:** keep the module ID as the core nomenclature and use one uniform pattern that extends to other libraries such as VCS:

  `ICHL-015-[schema-slug]-[variant]-[contributor-initials].[extension]`

  Use a descriptive schema slug and a variant such as `oc24` where applicable. Append the actual contributor’s two- or three-letter initials after the variant for transparency and attribution. For other libraries, replace `ICHL-015` with that library’s module ID.
- **Icon output:** use the Parametric Icon Schema’s 256×256 PNG format.
- **Compiler language:** use Python. Python is the compiler choice even though the legacy macros are also Python.

## Kickoff decisions

| Decision | My answer | Still open? (yes/no) |
| --- | --- | --- |
| Supported wall and parameter limits | Standard SEH4 structural wall; generic studs, one bottom/top plate, OSB and fasteners. Height, width, lumber, OSB, fastening, and spacing are parameters. Defer engineering feasibility limits to the validation/review stage. | Yes — engineering ranges and thresholds are for later validation. |
| OC16/OC24 pair | OC24 is the simplest starting example; OC16 is supported and relevant for taller structures. | No |
| Compiler language | Python compilers. | No |
| Icon raster size | 256×256 PNG. | No |
| Framing-only boundary | Include the single plates, studs, structural OSB, and their fasteners. Exclude other layers and services except where their requirements constrain the frame. | No |
| Validator responsibility | Check engineering references, feasibility, structural and cost requirements, and OSE specifications/filters; QC remains its own asset schema. | No |
| Wiki and repository outputs | Gallery of all 11 schemas and outputs on ICHL-015; repo holds schema, compiler, validator, and output files. | No |
| Final package | Compile the assets into an attractive, paper-conscious, novice-usable build package. | No |
| Filename pattern | `ICHL-015-[schema-slug]-[variant]-[contributor-initials].[extension]`, extended with other library/module IDs. | No |
| License and tool policy | OSC license; tools are open, with a preference for open-source options. | No |
| Budget | Low cost under OSE specifications; no dollar limit was stated. | Yes — no fixed cap. |
| Review | Marcin is ultimate reviewer; about 20 hours/week. A trade reviewer may help with construction correctness. | Yes — no specific trade reviewer named. |
| January publicity and testing | Start MVP testing January 7; publicity readiness is uncertain; involve more testers than Jack if possible. | Yes — campaign and tester roster to be confirmed. |

## References consulted

- [Iconic CAD Lead Announcement](https://wiki.opensourceecology.org/wiki/Iconic_CAD_Lead_Announcement)
- [Iconic CAD Schemas](https://wiki.opensourceecology.org/wiki/Iconic_CAD_Schemas)
- [Iconic CAD Housing Library Registry](https://wiki.opensourceecology.org/wiki/Iconic_CAD_Housing_Library_Registry)
- [Iconic CAD](https://iconiccad.com/)
- [Seed Eco-Home 4](https://wiki.opensourceecology.org/wiki/Seed_Eco-Home_4)
- [CCT Log — Nov 21 parallel development](https://wiki.opensourceecology.org/wiki/CCT_Log)
- [Parametric Icon Schema](https://wiki.opensourceecology.org/wiki/Parametric_Icon_Schema)
- [Schema–Compiler–Validator Method](https://wiki.opensourceecology.org/wiki/Schema-Compiler-Validator_Method)
- [OSE Filters](https://wiki.opensourceecology.org/wiki/The_OSE_Filter)
- [How to Make a BOM](https://wiki.opensourceecology.org/wiki/How_to_Make_a_BOM) — consulted for Step 2.

## Step 2: Schemas 1 to 6

**Date:** November 30, 2026  
**Project:** Curious Builder pilot · ICHL-015 Wall Framing  
**Scope:** First six schemas, building on the Step 1 wall configuration and decisions.

| Schema | Reference instance | Format and file names | Source material | Check | Known failure | Depends on |
| --- | --- | --- | --- | --- | --- | --- |
| **1. Parametric CAD Geometry** | Standard SEH4 structural wall; OC24 is the reference, with stud spacing at 12″, 16″, and 24″ as parameters for compiler-generated variants. Includes single top and bottom plates, studs, and front structural OSB; fasteners are out of this schema. | Text schema; Python compiler; standard CAD/graphics output such as FreeCAD or SVG as appropriate. Keep schema, compiler, and validator distinct and identifiable; index files on ICHL-015 and keep source in the repository. Apply the naming decisions below; exact ordering remains to be reconciled. | The Iconic CAD Schemas page defines geometry scope. For the wall-specific evidence, use ICHL-015’s third column, **Reference Information**, to find SEH4 material. No specific untrustworthy source was identified. | Check units, geometry, part count, and interference against physical intuition and known wall-construction standards, including the basic plate-and-stud arrangement. | Studs placed flat instead of on edge, incorrect alignment or on-center spacing, or missing OSB/on the wrong side. Fastener errors belong in Connections. | Geometry uses the wall parameters and structural intent; it feeds Connections, Semantics, BOM, Build Instructions, and Fabrication Drawings. Broader downstream links are based on the schema architecture and remain subject to implementation review. |
| **2. Connections and Connectors** | Specify screw or nail connections from studs to top and bottom plates and from OSB to studs. Include connector type, quantity, locations, and installation rules. Begin with standard values from codes/industry standards and adapt for seismic, high-wind, and other conditions. | Text schema; Python compiler; generated connection schedule in a standard tabular format (CSV is a reasonable default, not separately confirmed for this schema). Keep schema/compiler/validator separately identifiable and index on ICHL-015; use the repository for source files. | Codes and industry standards, with wall-specific evidence reached through ICHL-015’s **Reference Information** column. The specific SEH4 source locations and any source cautions remain to be identified. | Resolve each internal joint to named members, match quantities to the schedule, and check the selected connection against applicable standards and conditions. | Wrong or unsuitable fasteners (including smooth-shank instead of ring-shank, or wrong finish/use), insufficient or omitted fasteners, and sourcing a fastener without understanding its specification. Ring-shank is the stated requirement for this design; verify application-specific code requirements. | Depends on Geometry and Interface requirements; feeds BOM, Build Instructions, and Fabrication Drawings. Geometry describes the members; Connections describes how a joint is implemented. |
| **3. Semantics and Design Rationale** | Explain standard design choices and OSE-specific adaptations. Make rationale explicit in terms of OSE specifications and values, including low cost, modularity, human buildability, repairability, fewer parts/cuts/build steps, multi-purpose functionality, and fit within a larger product ecology. Put integrative design first: consider build engineering and design together. Start with a simple rationale and improve it iteratively. | Text schema; Python compiler; publish a readable generated explanation in a standard format and index with the schema/compiler/validator on ICHL-015. Exact rendered format is not yet specified. Use the shared naming convention pending resolution. | OSE design guides and CAD models, relevant industry standards/specifications, and references surfaced through ICHL-015’s **Reference Information** column. “Easy to build” and similar claims require evidence or study; no one source is presumed to settle every rationale. | Required decisions have sources; unsupported claims, assumptions, open questions, and review triggers remain visible. AI and contributors can help extract implicit rationale, with iteration and review. | Contributors may have no idea why a design choice was made, or may present implicit assumptions as fact. Subtle rationale can be missed or claimed without evidence. | References Geometry and Connections plus OSE specifications and source evidence; informs design review and the rationale behind other schemas. The detailed dependency graph is provisional. |
| **4. Bill of Materials (BOM)** | Initial cut: parts/materials, specifications, quantities, sourcing, and costs. Approved Vendor Lists and lead time are important variables. The rigorous BOM may also include vendor part numbers, minimum order quantities, substitutions, and geographic sources. | Text schema; Python compiler; CSV is the canonical generated purchasing table, with spreadsheet or visual views as additional presentations. Keep schema/compiler/validator identifiable and index on ICHL-015; source files in the repository. | OSE’s [How to Make a BOM](https://wiki.opensourceecology.org/wiki/How_to_Make_a_BOM) guide, plus wall-specific SEH4 evidence reached through ICHL-015’s **Reference Information** column. | Reconcile quantities to geometry and joints; recalculate costs from cited source data. | Wrong part/specification (for example, smooth versus ring-shank or galvanized versus plain when the design calls for a particular type), expensive/random sourcing, or missing AVL information that permits avoidable cost. | Uses Geometry, Connections, and Semantics; feeds procurement and Build Instructions. |
| **5. Build Instructions** | Detailed, ordered steps that tell a person exactly what to do, including setup and operations that experts might otherwise take for granted. Provide skill-adapted instruction sets based on the person’s skill, tools, and ability; beginners need explicit steps while advanced builders may need less detail. One content source can produce print-optimized and screen-optimized versions, with screen layouts for both phone and computer. | Text schema; Python compiler; produce screen and print renderings in suitable standard formats (exact file extensions remain open). Keep schema/compiler/validator distinct and identifiable; index on ICHL-015 and keep source in the repository. | SEH4 build instructions, CAD, photos, and linked evidence, found through ICHL-015’s **Reference Information** column. No specific untrustworthy source was identified; unsupported or missing steps should remain visible gaps. | A contributor at the selected skill level can follow the procedure without inventing missing operations; every included component has an installation step. Instructions should not invite inefficient or uncalled-for procedures. | Vague shorthand such as “snap a chalk line” without explaining setup; missing steps that force improvisation; or contributors inventing inefficient methods or unnecessary jigs. | Uses Geometry, Connections, BOM, and Semantics; feeds QC procedures and Construction Cheat Sheets. |
| **6. Fabrication Drawings** | Editable drawing definition and generated PDF/SVG sheets. Show relevant, nonduplicated dimensions that agree with the build method—for example, dimension to a stud center when the builder locates its center. Keep the core drawing set useful to everyone; skill-specific variants are a possible later extension. | Text schema and Python compiler under the shared convention; editable drawing definition plus PDF/SVG output. Human dimension placement/review is needed when automatic layout cannot reliably produce an attractive, sensible drawing. Index files on ICHL-015 and keep source in the repository. | SEH4 CAD and build material, reached through ICHL-015’s **Reference Information** column. No specific untrustworthy source was identified. | Check that dimensions agree with geometry, survive parameter changes, and match how the builder locates parts. Review visual clarity, including arrow size, crossings, and dimension placement. | Measuring to an edge when the procedure locates from the center; duplicate or unnecessary dimensions; cluttered/illegible graphics or misplaced automatic dimensions. | Depends on Geometry and Connections; feeds Build Instructions and QC. |

### First impressions for the team

- **Integrative design is the central rationale.** It combines build engineering with design, multi-purpose functionality, and fit within a larger ecology of products. Its subtleties require examples and repeated, iterative teaching; claims such as “easy to build” need evidence.
- **Keep schema boundaries explicit.** Geometry defines member form and OSB placement; Connections defines internal joints and fasteners; Interfaces states compatibility requirements at boundaries.
- **Do not let the tutor invent missing procedures.** Mark gaps for review. Instructions need explicit actions tailored to skill, tools, and ability, with useful screen/print and phone/computer views.
- **Drawing automation needs a quality boundary.** Core drawings should serve everyone, dimensions should match the real locating procedure, and complex dimension placement needs human review. Skill-specific drawing sets remain a later option.
- **Resolve the filename template before implementation.** Step 1 records `ICHL-015-[schema-slug]-[variant]-[contributor-initials].[extension]`. In Step 2, Marcin emphasized distinguishing schema, compiler, and validator and suggested a pattern beginning with `ICHL-015-[variant]-[author]-...`. The exact order and role tags need one agreed rule.
- **BOM maturity has stages.** The initial cut can be concise, but the schema should support AVL, lead time, and other rigorous sourcing fields so costs do not rely on arbitrary vendors.

## Parking lot

- Advanced blocking in multiple orientations.
- Precut versus cut-to-length studs.
- Insulation, electrical/plumbing services, and metal siding variants.
- Engineering feasibility limits and references for validator checks.
- Drag-and-drop assemblers, post-processing, and building compositions.
- AI-augmented image/video parsing and in-process QC beyond the initial January capture and processing.
- Confirm the January publicity plan, additional testers, trade reviewer, and any future numeric budget cap.
- Agree on the exact filename order and schema/compiler/validator role labels.
- Extend the initial BOM with complete AVL, part numbers, minimum order quantities, lead times, substitutions, and geographic sources.
- Decide how the tutor will capture a person’s skill level, tools, and abilities to select instruction variants; preserve beginner and advanced versions.
- Consider skill-adapted fabrication-drawing variants; keep the core set useful to everyone.
```
