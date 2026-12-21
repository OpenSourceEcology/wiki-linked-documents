# OSE Scaling Strategy Revision

Source: https://chatgpt.com/share/6a7cfb0e-2fac-83ea-bb71-24a0a8c4e25e
Date: 
Linked from: https://wiki.opensourceecology.org/wiki/Clarity_Log

## Question

I'm looking for clarity. See Key deliverables felt are 2028 all of GVCS for which Iconic CAD Tutor must be in a position to guide a minimum of 50 teams working on each machine. Process of development must be shown with many Visual Process Diagrams which scale the development to thousands, and potentially millions, of contributors. Millions is measurable.

- There was a dream called open hardware. It shall be realized: absolute abundance, with AI producers: a factory-in-a-box that fits on a trailer, and generates between $50-$200k of passive net valeu
- Scaling strategy is the Campus replication, but , see [OSE\_Scaling\_Strategy#August\_2026](https://wiki.opensourceecology.org/wiki/OSE_Scaling_Strategy#August_2026 "OSE Scaling Strategy") is not nuanced.
- Further clarity is needed on the meaning of [Topgrading](https://wiki.opensourceecology.org/wiki/Topgrading "Topgrading") in recruiting, and key [Supercooperator Psychometrics](https://wiki.opensourceecology.org/wiki/Supercooperator_Psychometrics "Supercooperator Psychometrics"). This is influenced by [Seth Godin](https://wiki.opensourceecology.org/wiki/Seth_Godin "Seth Godin")'s idea of minimum viable audience. Look at these links, and can you get me a more nuanced version of OSE Scaling Strategy?

## ChatGPT

Yes. After reading the August 2026 scaling strategy, the Topgrading pages, Supercooperator Psychometrics, the current GVCS/Iconic CAD material, and Seth Godin’s minimum/smallest viable audience work, I think the strategy needs one major conceptual upgrade:

> **OSE should not scale primarily by replicating Campuses. It should scale a civilization-development operating system that produces contributors, validated designs, productive enterprises, and finally Campuses.**

The Campus is an important physical manifestation of the system, but it is **not the fundamental unit of scale**.

The August 2026 strategy currently moves roughly from flagship Campus → prove repeatability → replicate certified Campuses, with “Build → Give → Teach → Replicate → Build Bigger” as the flywheel. That is strong as a narrative, but it does not yet specify the machinery required to coordinate thousands or millions of people. ([Open Source Ecology](https://wiki.opensourceecology.org/wiki/OSE_Scaling_Strategy))

## 1. Start with the 2028 constraint

I would make the 2028 deliverable brutally explicit:

**By the end of 2028, OSE is not merely trying to have prototypes of 50 GVCS machines. It is trying to have a civilization-grade, openly replicable industrial system.**

OSE's current GVCS material says GVCS 1.0 is targeted for 2028 and estimates roughly $1M of development effort per technology, or about $50M nominally for the full set. Meanwhile, the current productization standard is much more demanding than “it works”: optimized design, modularity, production readiness, open enterprise analysis, and independent economic replication. OSE presently identifies the Seed Eco-Home as the only product that fully clears that standard. ([Open Source Ecology](https://wiki.opensourceecology.org/wiki/GVCS?utm_source=chatgpt.com))

That means the real problem is:

```text
                    2028 DEFINITION OF DONE

50 technologies
      │
      ▼
Technically validated
      │
      ▼
Production engineered
      │
      ▼
Fully documented
      │
      ▼
Iconic-CAD encoded
      │
      ▼
AI-tutorable
      │
      ▼
Enterprise validated
      │
      ▼
Independent producer can replicate it
      │
      ▼
FACTORY-IN-A-BOX / CAMPUS-READY TECHNOLOGY
```

This should become the governing definition of GVCS completion.

---

# 2. The fundamental scaling unit should be the **Development Cell**

The current Campus concept assumes that physical campuses are the replication unit. I would insert two levels beneath the Campus.

```text
                  OSE SCALING STACK

                GLOBAL OSE NETWORK
                       ▲
                       │
              240-PERSON CAMPUS
                       ▲
                       │
             24-PERSON DEVELOPMENT
              / PRODUCTION CELL
                       ▲
                       │
               4–12 PERSON TEAM
                       ▲
                       │
              INDIVIDUAL BUILDER
                       ▲
                       │
              ICONIC CAD TUTOR
```

A Campus is therefore **a federation of interoperable productive cells**, rather than an indivisible franchise.

This is considerably easier to replicate.

Someone should not need land, millions of dollars, and 240 people before they can become an OSE node. The entry points become:

**person → team → development cell → microfactory → Campus seed → full Campus.**

The existing OSE collaboration architecture already emphasizes module decomposition precisely because modules allow parallel development. The current Iconic CAD specification similarly anticipates 100+ designers at the core Campus and 1,000+ remote collaborators. ([Open Source Ecology](https://wiki.opensourceecology.org/wiki/Iconic_CAD_Workflow_Specification?utm_source=chatgpt.com))

---

# 3. The 2028 organizational target is actually **2,500 teams**

Your “50 teams working on each machine” requirement clarifies the scaling requirement dramatically.

\[
50\ machines \times 50\ teams/machine = \mathbf{2,500\ parallel\ teams}
\]

If an average active team contains 12 people, that's roughly **30,000 active contributors**.

If teams average 24 people, that's **60,000**.

That is much bigger than a 240-person Campus, and it reveals the role of Iconic CAD:

> **Iconic CAD Tutor is not simply an educational product. It must become OSE's scalable technical management system.**

The current OSE Collaboration Protocol talks about coordinating around 2,000 developers; the newer Iconic CAD architecture talks about thousands in real-time remote collaboration. Your requirement is the next order of magnitude: thousands of *teams*, not simply thousands of individuals. ([Open Source Ecology](https://wiki.opensourceecology.org/wiki/OSE_Collaboration_Protocol?utm_source=chatgpt.com))

### Visual Process Diagram — one GVCS machine

```text
                         MACHINE OWNER
                              │
                   MACHINE INTEGRATION TEAM
                              │
              ┌───────────────┼───────────────┐
              │               │               │
           MODULE A         MODULE B         MODULE C ...
              │               │               │
        ┌─────┼─────┐   ┌─────┼─────┐   ┌─────┼─────┐
        T1    T2    T3   T4    T5    T6   T7    T8    T9
              │
              ▼
       ICONIC CAD TUTOR
              │
  ┌───────────┼─────────────┐
  │           │             │
Design     Analysis     Documentation
  │           │             │
  └───────────┼─────────────┘
              ▼
        VALIDATION GATE
              │
       ┌──────┴──────┐
       │             │
    REJECT/       ACCEPT/
    ITERATE       MERGE
                     │
                     ▼
             VALIDATED LIBRARY
                     │
                     ▼
              PHYSICAL BUILD
                     │
                     ▼
                TEST DATA
                     │
                     └──────────────► Tutor learns from
                                      validated knowledge
```

Run this architecture **50 times concurrently**.

---

# 4. Iconic CAD Tutor needs to become a recursive competence amplifier

The present Iconic CAD specification is already moving toward something much more significant than conventional CAD: schemas → validated modules → graphical icons → constraint validation → CAD → manufacturing information. AI is envisioned as helping produce and explain the engineering knowledge while humans remain responsible for validation. ([Open Source Ecology](https://wiki.opensourceecology.org/wiki/Iconic_CAD_Specification?utm_source=chatgpt.com))

I would formalize six roles for the Tutor:

```text
NEW CONTRIBUTOR
     │
     ▼
① ORIENT
"What machine? What module? What is currently needed?"
     │
     ▼
② TEACH
Just-in-time skills and engineering knowledge
     │
     ▼
③ DECOMPOSE
Convert unsolved problems into bounded contribution tasks
     │
     ▼
④ ASSIST
CAD / calculations / BOM / documentation / testing
     │
     ▼
⑤ VALIDATE
Run rules, tests, interface checks and review gates
     │
     ▼
⑥ ROUTE
Merge contribution or return specific corrective work
     │
     ▼
CONTRIBUTOR BECOMES MORE CAPABLE
     │
     └──────────────────────────────► teaches next contributor
```

That last step is crucial.

**The Tutor should not merely answer questions. It should manufacture increasingly autonomous contributors.**

Its north-star metric should therefore not be conversations or tokens. It should be:

> **validated independent contributor capacity created per unit time.**

---

# 5. This is how “millions of contributors” becomes measurable

I would strongly distinguish **audience** from **contributors**.

A million YouTube viewers is not a million contributors.

A million accounts is not a million contributors.

A defensible million-contributor claim requires a **Contribution Ledger**.

```text
GLOBAL PUBLIC
   │
   │  C0 — reached
   ▼
OSE AUDIENCE
   │
   │  C1 — registered
   ▼
LEARNERS
   │
   │  C2 — tutor competency completed
   ▼
ACTIVATED CONTRIBUTORS
   │
   │  C3 — first submission
   ▼
VALIDATED CONTRIBUTORS
   │
   │  C4 — ≥1 accepted contribution
   ▼
REPEAT CONTRIBUTORS
   │
   │  C5 — ≥3 validated contributions
   ▼
CERTIFIED CONTRIBUTORS
   │
   │  C6 — demonstrated work competency
   ▼
TEAM LEADS
   │
   ▼
ENTERPRISE OPERATORS
   │
   ▼
CAMPUS FOUNDERS
```

Then OSE can state precisely:

**“1,000,000 validated contributors” = one million unique humans with at least one attributable contribution that passed an explicit validation gate.**

Every contribution record contains:

```text
Contributor ID
     +
Machine
     +
Module
     +
Task
     +
Artifact
     +
Version
     +
Reviewer / automated validation
     +
Status
     +
Date
```

Now “millions” is an auditable engineering metric rather than rhetoric.

An illustrative capacity funnel—not a forecast—might be:

```text
1,000,000 activated people
          │
          ▼
300,000 first submissions
          │
          ▼
100,000 accepted contributors
          │
          ▼
30,000 persistent active developers
          │
          ▼
2,500 parallel teams × ~12 people
          │
          ▼
50 GVCS machine programs
```

OSE's Control Room already points toward metrics such as active developers, Iconic CAD modules completed, products reaching proven enterprise release, and Campuses started. I would make this contributor-state funnel part of the Control Room. ([Open Source Ecology](https://wiki.opensourceecology.org/wiki/OSE_Control_Room?utm_source=chatgpt.com))

---

# 6. Campus replication becomes the **deployment layer**, not the whole scaling strategy

The existing August strategy is strongest here conceptually, but it conflates replication with scaling.

I would rewrite the relationship as:

```text
             KNOWLEDGE SCALE
Iconic CAD + AI Tutor + open libraries
                    │
                    ▼
            CONTRIBUTOR SCALE
       thousands → tens of thousands
                    │
                    ▼
             PRODUCT SCALE
      50 machines / 500+ modules
                    │
                    ▼
            ENTERPRISE SCALE
        factory-in-a-box nodes
                    │
                    ▼
             CAMPUS SCALE
        24 → 240 person campuses
                    │
                    ▼
          CIVILIZATION SCALE
     thousands of interoperable campuses
```

**Digital replication precedes physical replication.**

This removes the biggest danger in a Campus-first strategy: capital intensity.

Instead of having to replicate an entire civilization Campus immediately, people can replicate its **productive DNA** incrementally.

---

# 7. Factory-in-a-box should be the economic replication primitive

I think this is the strongest bridge between the old open-hardware dream and the new AI era.

OSE has long described open microfactories as vehicles for distributed production, enterprise, training, and eventually owner-light or automated income. ([Open Source Ecology](https://wiki.opensourceecology.org/wiki/D3D_Business_Model?utm_source=chatgpt.com))

But your concept needs a hard specification.

### Factory-in-a-Box Definition of Done

```text
VALIDATED GVCS DESIGN
       │
       ▼
AUTOMATED PRODUCTION CELL
       │
       ├─ trailer transportable
       ├─ rapid installation
       ├─ remote monitoring
       ├─ automated scheduling
       ├─ QA procedures
       ├─ automated documentation
       ├─ maintenance diagnostics
       ├─ open BOM
       └─ open enterprise model
       │
       ▼
LOCAL CUSTOMER DEMAND
       │
       ▼
$50k–$200k TARGET
ANNUAL OWNER-LIGHT NET VALUE
       │
       ▼
SURPLUS CAPITAL
       │
       ├──► another factory
       ├──► another developer
       └──► another Campus
```

I would avoid using **passive income** without qualification.

For an industrial system, define it operationally:

> **Owner-light = after stabilization, routine owner attention remains below X hours/week while labor, consumables, maintenance, depreciation, returns, energy, shipping, and machine downtime are already accounted for.**

Then `$50k–$200k` becomes testable.

It is much more credible than saying the machine generates passive value.

The dream of open hardware is realized when somebody can take:

**open knowledge + automated production + validated demand**

and produce a livelihood **without paying an intellectual-property toll to participate in production**.

---

# 8. Topgrading should mean **topgrading the evidence**, not hunting for superheroes

The present OSE definition describes Topgrading broadly as identifying the “best” people, technologies, organizations, and ideas, then learning from them. ([Open Source Ecology](https://wiki.opensourceecology.org/wiki/Topgrading))

That is useful for benchmarking.

For recruiting, though, I would change the language substantially.

> **OSE Topgrading = systematically finding the highest demonstrated fit between a person, a role, and the OSE collaborative mission.**

Not:

> find impressive people.

This distinction protects you against prestige bias, charisma bias, credentials, founder similarity, and brilliant-but-destructive collaborators.

OSE itself already says, essentially, **“supercooperators, not superstars”**, and that collaborative capacity may be more important than preexisting technical skill because technical capability can be learned. ([Open Source Ecology](https://wiki.opensourceecology.org/wiki/Open_Source_Ecology_Specifications?utm_source=chatgpt.com))

The selection system should therefore be:

```text
LARGE APPLICANT POOL
       │
       ▼
MISSION SELF-SELECTION
       │
       ▼
STRUCTURED ROLE SCORECARD
       │
       ▼
REAL OSE WORK SAMPLE
       │
       ▼
COLLABORATIVE BUILD / DESIGN SPRINT
       │
       ▼
STRUCTURED BEHAVIORAL INTERVIEW
       │
       ▼
PUBLIC WORK / REFERENCES
       │
       ▼
30–90 DAY CONTRIBUTION TRACE
       │
       ▼
ROLE CERTIFICATION
       │
       ▼
LEADERSHIP — only after demonstrated cooperation
```

That is also much closer to evidence-based personnel selection. Structured interviews and work samples are among the strongest practical selection methods because candidates are evaluated using standardized, job-relevant evidence rather than intuition. ([U.S. Office of Personnel Management](https://www.opm.gov/policy-data-oversight/assessment-and-selection/other-assessment-methods/structured-interviews/?utm_source=chatgpt.com))

---

# 9. I would also tighten “Supercooperator Psychometrics”

The current page contains valuable intuitions—builder mentality, giving, courage, growth mindset, emotional intelligence, possibility orientation—but it mixes **psychological constructs, moral philosophy, spirituality, and cultural aspirations**. ([Open Source Ecology](https://wiki.opensourceecology.org/wiki/Supercooperator_Psychometrics))

That is fine for a philosophy of human development.

It is dangerous as a recruiting psychometric.

I would split it into three layers:

| Layer | Purpose | Examples |
|---|---|---|
| **Observable behavior** | Selection | keeps commitments, documents work, shares credit, repairs conflict, asks for evidence |
| **Psychometric indicators** | Supplemental signal | honesty-humility, conscientiousness, openness/learning orientation |
| **Developmental ideals** | Education/culture | courage, abundance mindset, expanded consciousness, meaning |

In particular, **Expanded Consciousness should not be a recruiting gate**. Someone does not need to share a specific spiritual interpretation to be an outstanding open-source engineer or supercooperator.

A much stronger six-factor Supercooperator model would be:

**Integrity / Honesty-Humility → Reliability / Conscientiousness → Learning Agility → Generosity / Knowledge Sharing → Conflict Repair / Emotional Regulation → Epistemic Humility / Evidence Seeking.**

There is empirical justification for including honesty-humility as a supplemental signal: meta-analytic work finds it particularly associated with lower counterproductive work behavior, while its direct relationship with ordinary task performance is considerably smaller. ([PubMed](https://pubmed.ncbi.nlm.nih.gov/31192647/?utm_source=chatgpt.com))

But the **actual swarm audition should outweigh the personality test**.

If someone says they are generous, collaborative and growth-minded but hoards files, misses deadlines and becomes defensive under review, the behavior wins.

---

# 10. Seth Godin solves the apparent contradiction between “topgrading” and “millions”

This is where his Minimum/Smallest Viable Audience idea becomes particularly useful.

Godin's argument is not “remain small.” It is to start with the **smallest group for whom you can create something exceptionally valuable**, rather than watering the offering down for everyone. If that group becomes deeply engaged, it can become the propagation kernel. ([Seth's Blog](https://seths.blog/2019/03/the-minimum-viable-audience-2/?utm_source=chatgpt.com))

So OSE should not initially recruit “millions of people who care about sustainability.”

That audience is hopelessly broad.

The initial audience is something more like:

> **People who want to become technically capable producers, work openly, build real things, collaborate intensely, teach what they learn, and use productive enterprise to increase human agency.**

That is the **Minimum Viable OSE Audience**.

And within it, find the Minimum Viable Nucleus:

```text
24–100 exceptional early participants
              │
              ▼
They become productive
              │
              ▼
They document everything
              │
              ▼
They improve the Tutor
              │
              ▼
They teach the next 1,000
              │
              ▼
Those 1,000 teach 10,000
              │
              ▼
10,000 enable 100,000
              │
              ▼
100,000 enable 1,000,000
```

**Topgrading determines quality at the nucleus. Open collaboration determines scale at the perimeter.**

Those are not contradictory strategies.

---

# 11. The resulting OSE scaling flywheel

I would replace the single August flywheel with **four interlocking flywheels**.

### Development

```text
DECOMPOSE
   ↓
CONTRIBUTE
   ↓
VALIDATE
   ↓
MERGE
   ↓
BUILD
   ↓
TEST
   ↓
ENCODE IN ICONIC CAD
   └──────────────► DECOMPOSE FASTER
```

### Human capacity

```text
RECRUIT
   ↓
AUDITION
   ↓
TRAIN
   ↓
CONTRIBUTE
   ↓
CERTIFY
   ↓
LEAD
   ↓
TEACH
   └──────────────► RECRUIT
```

### Economic

```text
OPEN PRODUCT
   ↓
FACTORY-IN-A-BOX
   ↓
LOCAL PRODUCTION
   ↓
SURPLUS
   ↓
FUND R&D
   ↓
BETTER OPEN PRODUCT
```

### Physical replication

```text
BUILDER
   ↓
TEAM
   ↓
MICROFACTORY
   ↓
24-PERSON CELL
   ↓
CAMPUS SEED
   ↓
240-PERSON CAMPUS
   ↓
NEW CAMPUS FOUNDERS
   └──────────────► BUILDER
```

Together:

```text
           ┌──────── AI / ICONIC CAD ────────┐
           │                                  │
           ▼                                  │
 PEOPLE → KNOWLEDGE → MACHINES → ENTERPRISES │
   ▲                       │                  │
   │                       ▼                  │
   └──── CAMPUSES ← MICROFACTORIES ←─────────┘
```

That, to me, is the more complete meaning of **Build → Give → Teach → Replicate → Build Bigger**.

---

## The condensed rewrite I would put at the top of *OSE Scaling Strategy*

**OSE scales capability before it scales real estate.** The fundamental replication unit is not the Campus alone, but a civilization-development operating system consisting of Iconic CAD, the Iconic CAD Tutor, modular product-development workflows, trained development cells, open enterprises, and standardized productive infrastructure. Campuses are federations of these smaller units.

The immediate 2028 objective is completion of GVCS 1.0 as 50 civilization-grade product releases. To make this possible, Iconic CAD must evolve into a coordination and learning system capable of guiding at least 50 parallel teams per GVCS technology—2,500 teams across the complete GVCS. Each technology is decomposed into independently contributable modules, with AI providing onboarding, task decomposition, technical assistance, documentation, validation support, and routing into human-reviewed integration workflows.

OSE therefore scales through progressively larger units: **individual → team → development cell → microfactory → Campus seed → Campus → global network**. Digital knowledge and contributor replication occur before capital-intensive physical Campus replication.

Recruitment begins not with a mass audience but with a minimum viable audience of unusually aligned builders and supercooperators. Topgrading means evidence-based selection for demonstrated role and mission fit, using real work, structured assessment, collaboration history, reliability, integrity, learning capacity, and knowledge-sharing behavior rather than prestige or personality alone. This high-quality nucleus develops the systems through which participation can subsequently expand to thousands and millions.

Millions of contributors are made measurable through a public contribution architecture that distinguishes audience, learners, first-time contributors, validated contributors, persistent contributors, certified contributors, team leads, enterprise operators, and Campus founders. Every accepted contribution is attributable to a person, machine, module, version, artifact, and validation event.

The economic replication primitive is the **Factory-in-a-Box**: an open, increasingly autonomous production system capable of being deployed locally, potentially on a trailer-scale platform, with validated products, open BOMs, automated production workflows, remote diagnostics, quality control, maintenance procedures, and an open enterprise model. The target is demonstrable owner-light annual net value in the $50,000–$200,000 range, with surplus capable of financing additional productive capacity, open-source R&D, and Campus formation.

The result is a recursive system:

**People build machines. Machines build productive enterprises. Enterprises fund people. People improve the knowledge system. The knowledge system makes the next generation of people and machines easier to create. Campuses concentrate these capabilities physically, and then reproduce them elsewhere.**

That is much closer to a credible path from the original dream of **open hardware** to **absolute abundance through distributed AI-assisted producers**.

## Question

Iconic CAD tutor needs to become not only a recursive competence amplifier, but a recursive design amplifier. So competence refers to the operators, but actual designs are what the operators use. Answer in one paragraph.

## ChatGPT

Exactly: **Iconic CAD Tutor should be conceived as both a recursive competence amplifier and a recursive design amplifier**—the first scales the capability of human operators, while the second scales the quality, completeness, modularity, and generativity of the designs those operators use. Every validated contribution should therefore do two things simultaneously: increase the contributor’s ability to solve progressively harder problems, and improve the shared design system so that the next contributor starts from a more capable baseline. In this architecture, operators do not merely learn to use existing designs; they continuously refine modules, interfaces, rules, test data, manufacturing logic, and design patterns that are captured by Iconic CAD and made reusable by everyone else. Thus the recursion is dual: **better designs produce more capable operators, and more capable operators produce better designs**, creating an accelerating loop in which both human competence and the open technological commons compound over time.

## Question

- Resolve tension between OSE Campus being a node of real life, vs a 'business' - which it is not - it is a life's work of right livelihood and non-dual existence. How to reconcile with notions of 'enterprise' - which is probably what is needed to scale? Did Ghandi scale through weaving enterprise?

## ChatGPT

The tension disappears if **enterprise is treated as a means of provisioning and propagation, not as the identity or purpose of the Campus**. An OSE Campus is fundamentally a **node of integrated life**—right livelihood, learning, production, family/community, ecological stewardship, personal development, and contribution to the commons are not separated into “work” and “life.” Enterprise is simply the metabolic system that allows this way of life to sustain and reproduce itself: it converts useful production into livelihoods, surplus, equipment, R&D, and the capital needed for another node. In that sense, **the Campus is not a business; it contains enterprises**, just as a living organism contains metabolic organs without existing for the sake of metabolism. Gandhi provides a strong precedent. Khadi was explicitly part of his *Constructive Programme* for swaraj alongside education, sanitation, economic equality, village industries, communal unity, and other dimensions of whole social life; he described khadi as the beginning of economic freedom and equality, rooted in decentralized village labor and production. ([Gandhi Smriti and Darshan Samiti](https://www.gandhismriti.gov.in/programmes/constructive-programme?utm_source=chatgpt.com)) He therefore did, in an important sense, **scale through productive enterprise—but not enterprise as conventional capitalist business**. Spinning and weaving were simultaneously livelihood, discipline, political action, decentralization technology, cultural symbol, and a practical mechanism through which millions could participate in swaraj; Gandhi explicitly argued that widespread spinning and weaving could supplement the earnings of millions while reducing economic dependence. ([Mahatma Gandhi Website](https://www.mkgandhi.org/selectedletters/08khadi_and_village_industry.php?utm_source=chatgpt.com)) The analogous OSE formulation would be: **“Enterprise is the economic implementation of right livelihood.”** Factory-in-a-Box enterprises should therefore not maximize profit as an end; they should maximize *productive autonomy*: provide dignified livelihood with progressively less drudgery, fund the commons, expand human capability, and generate sufficient surplus to replicate the productive system. The scaling loop then becomes **Right Livelihood → Productive Enterprise → Abundance/Surplus → Open Knowledge and Human Development → Replication → More Right Livelihood**. Gandhi's charkha was powerful precisely because an ordinary person's productive act became inseparable from the civilization they were trying to create; the GVCS/AI-producer analogue would seek the same non-duality at a technologically much higher level.
