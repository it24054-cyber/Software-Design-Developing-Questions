
# 📘 Software Engineering — Software Design
### OBE-Based Question Paper · Bloom's Taxonomy · BNQF-Aligned

![Marks](https://img.shields.io/badge/Total%20Marks-40-blue)
![Time](https://img.shields.io/badge/Time-1%20Hour-orange)
![Domain](https://img.shields.io/badge/Domain-Cognitive-green)
![Bloom](https://img.shields.io/badge/Bloom-L1%20Remember%20%7C%20L2%20Understand-purple)
![BNQF](https://img.shields.io/badge/Framework-BNQF-red)

**Prepared by:** Mohammed Azraf Hossain Afsin · **ID:** IT 24054
**Department:** Information and Communication Technology (ICT), MBSTU

---

## 📑 Table of Contents
1. [Assessment Blueprint](#1--assessment-blueprint)
2. [Course Outcomes (CO)](#2--course-outcomes-co)
3. [Question Paper](#3--question-paper)
4. [Marking Scheme](#4--marking-scheme-expected-answers)
5. [CO–Question Mapping](#5--co-question-mapping)
6. [Bloom's Taxonomy Distribution](#6--blooms-taxonomy-distribution)
7. [BNQF Alignment](#7--bnqf-alignment)

---

## 1. 🎯 Assessment Blueprint

| Item | Detail |
|---|---|
| **Course** | Software Engineering |
| **Topic** | Software Design (source: `4-SoftEng-Design.pdf`) |
| **Total Marks** | 40 |
| **Duration** | 1 hour |
| **Domain** | Cognitive |
| **Bloom Levels** | L1 Remember (Knowledge) · L2 Understand (Comprehension) |
| **Framework** | BNQF — *Knowledge and Understanding* descriptor |
| **Approach** | Outcome-Based Education (OBE) |

### ⏱ Time Plan

| Section | Type | Questions | Marks | Suggested Time |
|---|---|---|---|---|
| A | Short answer | 10 × 1 mark | 10 | ~10 min |
| B | Descriptive | 5 × 6 marks | 30 | ~50 min (10 min each) |

> **Note:** The five COs below are drafted from the slide content. If your official course COs are worded differently, replace the statements; the mapping tables remain valid.

---

## 2. 🧭 Course Outcomes (CO)

After completing the *Software Design* unit, a student should be able to:

| CO | Statement | Bloom |
|---|---|---|
| **CO1** | Recall and explain fundamental design concepts (modularity, coupling, cohesion, abstraction, information hiding) and interpret OO design metrics (CBO, LCOM, WMC, RFC, DIT, NOC). | L1–L2 |
| **CO2** | Describe architectural styles: layered, event-based, MVC, blackboard, pipes and filters. | L1–L2 |
| **CO3** | Explain the intent, structure, benefits and liabilities of GoF design patterns. | L1–L2 |
| **CO4** | Explain enterprise application architecture patterns (Domain Model, Service Layer, Data Mapper, O/R mapping, Page/Front Controller, Template/Transform View). | L1–L2 |
| **CO5** | Describe user interface design principles, interaction modalities and information presentation guidelines. | L1–L2 |

---

## 3. 📝 Question Paper

**Instructions:** Answer **all** questions. Write clearly and give examples where asked.

### Section A — Short Answer (10 × 1 = 10 marks) · *Bloom L1: Remember*

| Q | Question | Marks | CO | Bloom |
|---|---|:---:|:---:|:---:|
| 1 | What is the input of the software design process? | 1 | CO1 | L1 |
| 2 | Define *coupling*. | 1 | CO1 | L1 |
| 3 | Which type of cohesion is the highest (most desirable)? | 1 | CO1 | L1 |
| 4 | In a layered architecture, on which layer may a given layer depend? | 1 | CO2 | L1 |
| 5 | In MVC, which component takes user input and updates the model? | 1 | CO2 | L1 |
| 6 | Name the three categories of GoF design patterns. | 1 | CO3 | L1 |
| 7 | State the intent of the Singleton pattern. | 1 | CO3 | L1 |
| 8 | What does the Identity Field pattern store in an object? | 1 | CO4 | L1 |
| 9 | Name the three inheritance-mapping patterns used in O/R mapping. | 1 | CO4 | L1 |
| 10 | Name any two UI design principles. | 1 | CO5 | L1 |

### Section B — Descriptive (5 × 6 = 30 marks) · *Bloom L2: Understand*

**Q11. (CO1 · L2 · 6 marks)**
- a) Compare *coupling* and *cohesion*, and explain why low coupling with high cohesion indicates a good design. **(2)**
- b) Explain what the metrics **CBO** and **WMC** measure. **(2)**
- c) For `LCOM2 = 1 − (Σ maᵢ) / (m · a)`, explain what the values `LCOM2 = 0` and `LCOM2 = 1` indicate. **(2)**

**Q12. (CO2 · L2 · 6 marks)**
Explain the **layered**, **event-based** and **pipes-and-filters** architectural styles. For each, describe the main idea and give one real-world example. **(2 + 2 + 2)**

**Q13. (CO3 · L2 · 6 marks)**
Explain the **Strategy** and **Template Method** patterns. For each, state its intent, one benefit and one liability. Then state one key difference between them. **(2 + 2 + 2)**

**Q14. (CO4 · L2 · 6 marks)**
Explain **Single Table**, **Class Table** and **Concrete Table** Inheritance. For each, give one advantage and one disadvantage. **(2 + 2 + 2)**

**Q15. (CO5 · L2 · 6 marks)**
- a) Explain any **three** UI design principles. **(3)**
- b) Explain any **three** UI interaction modalities. **(3)**

---

## 4. ✅ Marking Scheme (Expected Answers)

### Section A (1 mark each)

| Q | Expected Answer |
|---|---|
| 1 | Requirements (the requirements specification). |
| 2 | A measure of the interdependence among components (modules) in a program. |
| 3 | Functional cohesion. |
| 4 | Only on the next (immediately lower) layer. |
| 5 | Controller. |
| 6 | Creational, Structural, Behavioral. |
| 7 | Ensure a class has only **one instance** and provide a **global point of access** to it. |
| 8 | The primary key of the database table, tying the in-memory object to its table row. |
| 9 | Single Table Inheritance, Class Table Inheritance, Concrete Table Inheritance. |
| 10 | Any two of: learnability, user familiarity, consistency, minimal surprise, recoverability, user guidance, user diversity. |

### Section B

#### Q11 (6 marks)
| Part | Expected points | Marks |
|---|---|:---:|
| a | Coupling = interdependence **between** components; cohesion = strength of association of elements **within** a component *(1)*. Low coupling → changes ripple less; high cohesion → each component has one focused responsibility, so the design is easier to understand, test and maintain *(1)*. | 2 |
| b | **CBO** = number of other classes a class is coupled to / uses *(1)*. **WMC** = sum of complexities of a class's methods (by LOC or McCabe) *(1)*. | 2 |
| c | `LCOM2 = 0` → every method uses every attribute (perfect cohesion) *(1)*. `LCOM2 = 1` → no method uses any attribute (worst cohesion) *(1)*. | 2 |

#### Q12 (6 marks — per style: 1 for idea + 1 for example)
| Style | Main idea | Example |
|---|---|---|
| **Layered** | Components are organized in layers; each layer depends only on the next lower layer. | Presentation → Business → Data layers (3-tier web app). |
| **Event-based** | Producers publish events; consumers register for and receive them via event distribution (loose coupling). | GUI event handling (button click). |
| **Pipes & Filters** | Filters perform computation; data flows between them through pipes (streams). | `ls -l \| grep "Aug" \| sort \| more` |

#### Q13 (6 marks)
| Pattern | Intent (1) | Benefit / Liability (1) |
|---|---|---|
| **Strategy** | Define a family of interchangeable, encapsulated algorithms so the algorithm varies independently of its clients. | *Benefit:* new strategies can be added without changing the Context; no complex conditionals; swappable at runtime. *Liability:* a common interface is hard to define; more objects. |
| **Template Method** | Define the skeleton of an algorithm in a base class and defer some steps to subclasses. | *Benefit:* code reuse, less duplication. *Liability:* subclass writers must know which operations to override. |

**Key difference (2 marks, any one with explanation):** Strategy uses **composition/delegation** and can change at **runtime**; Template Method uses **inheritance** and is fixed at **compile time**.

#### Q14 (6 marks — 2 per pattern: 1 advantage + 1 disadvantage)
| Pattern | Structure | Advantage | Disadvantage |
|---|---|---|---|
| **Single Table** | One table for the whole hierarchy | No joins; refactoring fields doesn't change the DB | Wasted/irrelevant (NULL) columns; table may grow too large |
| **Class Table** | One table per class | No wasted space; mapping is straightforward | Needs joins or multiple queries; refactoring changes the DB |
| **Concrete Table** | One table per concrete (leaf) class | Self-contained tables; no joins | Data redundancy; a superclass field change requires changing every table |

#### Q15 (6 marks — 1 mark per correctly explained item)
- **(a) UI design principles (any 3):** learnability, user familiarity, consistency, minimal surprise, recoverability, user guidance, user diversity.
- **(b) Interaction modalities (any 3):** question-answer, direct manipulation, menu selection, form fill-in, command language, natural language.

---

## 5. 🔗 CO–Question Mapping

| Question | Marks | CO1 | CO2 | CO3 | CO4 | CO5 | Bloom |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Q1 | 1 | ✔ | | | | | L1 |
| Q2 | 1 | ✔ | | | | | L1 |
| Q3 | 1 | ✔ | | | | | L1 |
| Q4 | 1 | | ✔ | | | | L1 |
| Q5 | 1 | | ✔ | | | | L1 |
| Q6 | 1 | | | ✔ | | | L1 |
| Q7 | 1 | | | ✔ | | | L1 |
| Q8 | 1 | | | | ✔ | | L1 |
| Q9 | 1 | | | | ✔ | | L1 |
| Q10 | 1 | | | | | ✔ | L1 |
| Q11 | 6 | ✔ | | | | | L2 |
| Q12 | 6 | | ✔ | | | | L2 |
| Q13 | 6 | | | ✔ | | | L2 |
| Q14 | 6 | | | | ✔ | | L2 |
| Q15 | 6 | | | | | ✔ | L2 |

### 📊 Marks per CO

| CO | Section A | Section B | Total | % |
|---|:---:|:---:|:---:|:---:|
| CO1 | 3 | 6 | 9 | 22.5% |
| CO2 | 2 | 6 | 8 | 20% |
| CO3 | 2 | 6 | 8 | 20% |
| CO4 | 2 | 6 | 8 | 20% |
| CO5 | 1 | 6 | 7 | 17.5% |
| **Total** | **10** | **30** | **40** | **100%** |

```mermaid
pie title Marks Distribution by CO (Total 40)
    "CO1 (9)" : 9
    "CO2 (8)" : 8
    "CO3 (8)" : 8
    "CO4 (8)" : 8
    "CO5 (7)" : 7
```

---

## 6. 🧱 Bloom's Taxonomy Distribution

| Level | Domain | Action verbs used | Marks | % |
|---|---|---|:---:|:---:|
| **L1 Remember** (Knowledge) | Cognitive | define, name, state, what | 10 | 25% |
| **L2 Understand** (Comprehension) | Cognitive | explain, describe, compare, give example | 30 | 75% |
| L3–L6 (Apply → Create) | — | — | 0 | 0% |

```mermaid
pie title Bloom's Level Distribution
    "L1 Remember (10)" : 10
    "L2 Understand (30)" : 30
```

```
 L6  Create      ░░░░░░░░░░  0%   (not assessed)
 L5  Evaluate    ░░░░░░░░░░  0%   (not assessed)
 L4  Analyze     ░░░░░░░░░░  0%   (not assessed)
 L3  Apply       ░░░░░░░░░░  0%   (not assessed)
 L2  Understand  ██████████ 75%   ◀ Section B
 L1  Remember    ███░░░░░░░ 25%   ◀ Section A
```

---

## 7. 🏛 BNQF Alignment

This paper targets the **Knowledge and Understanding** descriptor of the Bangladesh National Qualifications Framework (BNQF), at the undergraduate level.

| BNQF expectation | How this paper assesses it |
|---|---|
| Recall of facts, terms and concepts | **Section A** — definitions, names, intents, categories |
| Understanding of principles, patterns and techniques | **Section B** — explanation, comparison, examples, trade-offs |

Higher-order skills (application, analysis, design) are **not** assessed here. They are better covered through assignments, lab work or a project.

---

<p align="center"><i>Outcome-Based · Bloom-Aligned · BNQF-Compliant</i></p>
