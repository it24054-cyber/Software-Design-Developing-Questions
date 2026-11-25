# Software Engineering: Software Design
## OBE-Based Assessment (Bloom's Taxonomy, BNQF-Aligned)

| Item | Detail |
|---|---|
| Course | Software Engineering |
| Topic source | *4-SoftEng-Design.pdf* (Software Design slides) |
| Total marks | 40 |
| Time | 1 hour |
| Domain | Cognitive |
| Bloom levels | L1 Remember (Knowledge), L2 Understand (Comprehension) |
| Framework | BNQF-aligned (knowledge and understanding descriptors) |

> **Note:** The five COs below are drafted from the slide content. Replace the wording with your official course COs if they differ. The mapping table will still apply.

---

## 1. Course Outcomes (CO)

| CO | Statement | Bloom level |
|---|---|---|
| **CO1** | Recall and explain fundamental software design concepts (modularity, coupling, cohesion, abstraction, information hiding) and interpret OO design metrics (CBO, LCOM, WMC, RFC, DIT, NOC). | L1-L2 |
| **CO2** | Describe architectural styles (layered, event-based, MVC, blackboard, pipes and filters). | L1-L2 |
| **CO3** | Explain the intent, structure, benefits and liabilities of GoF design patterns. | L1-L2 |
| **CO4** | Explain enterprise application architecture patterns (Domain Model, Service Layer, Data Mapper, O/R mapping, Page/Front Controller, Template/Transform View). | L1-L2 |
| **CO5** | Describe user interface design principles, interaction modalities and information presentation guidelines. | L1-L2 |

---

## 2. Question Paper

**Instructions:** Answer all questions. Section A carries 10 marks (about 10 min). Section B carries 30 marks (about 50 min).

### Section A: Short Answer (10 × 1 = 10 marks), Bloom L1 Remember

| Q | Question | Marks | CO | Bloom |
|---|---|---|---|---|
| 1 | What is the input of the software design process? | 1 | CO1 | L1 |
| 2 | Define *coupling*. | 1 | CO1 | L1 |
| 3 | Which type of cohesion is the highest (most desirable)? | 1 | CO1 | L1 |
| 4 | In a layered architecture, on which layers may a given layer depend? | 1 | CO2 | L1 |
| 5 | In MVC, which component takes user input and updates the model? | 1 | CO2 | L1 |
| 6 | Name the three categories of GoF patterns. | 1 | CO3 | L1 |
| 7 | State the intent of the Singleton pattern. | 1 | CO3 | L1 |
| 8 | What does the Identity Field pattern store in an object? | 1 | CO4 | L1 |
| 9 | Name the three inheritance-mapping patterns used in O/R mapping. | 1 | CO4 | L1 |
| 10 | Name any two UI design principles. | 1 | CO5 | L1 |

### Section B: Descriptive (5 × 6 = 30 marks), Bloom L2 Understand

**Q11. (CO1, L2, 6 marks)**
a) Distinguish between coupling and cohesion, and explain why low coupling and high cohesion indicate a good design split. (2)
b) Explain what CBO and WMC measure. (2)
c) For LCOM2 = 1 − Σmaᵢ/(m·a), explain what the values LCOM2 = 0 and LCOM2 = 1 indicate. (2)

**Q12. (CO2, L2, 6 marks)**
Explain the layered, event-based and pipes-and-filters architectural styles. For each, describe the main idea and give one real-world example. (2 + 2 + 2)

**Q13. (CO3, L2, 6 marks)**
Explain the Strategy and Template Method patterns. For each, state its intent, one benefit and one liability. Then state one key difference between them. (2 + 2 + 2)

**Q14. (CO4, L2, 6 marks)**
Explain Single Table, Class Table and Concrete Table Inheritance. For each, give one advantage and one disadvantage. (2 + 2 + 2)

**Q15. (CO5, L2, 6 marks)**
a) Explain any three UI design principles. (3)
b) Explain any three UI interaction modalities. (3)

---

## 3. Marking Scheme (Expected Answers)

### Section A (1 mark each)
1. Requirements.
2. A measure of the interdependence among components in a program.
3. Functional cohesion.
4. Only on the next layer.
5. Controller.
6. Creational, Structural, Behavioral.
7. Ensure a class has only one instance and provide a global point of access to it.
8. The primary key of the database table (to tie the in-memory object to the table row).
9. Single Table, Class Table, Concrete Table Inheritance.
10. Any two of: learnability, user familiarity, consistency, minimal surprise, recoverability, user guidance, user diversity.

### Section B
**Q11**
- (a) Coupling is interdependence *between* components. Cohesion is the strength of association of elements *within* a component. Low coupling means changes ripple less. High cohesion means a component has one focused responsibility. (1 for definitions + 1 for why)
- (b) CBO is the number of classes used by a class. WMC is the sum of the complexities of a class's methods (LOC or McCabe). (1 + 1)
- (c) LCOM2 = 0 means every method uses every attribute (perfect cohesion). LCOM2 = 1 means no method uses any attribute (worst cohesion). (1 + 1)

**Q12** (per style: 1 for idea, 1 for example)
- Layered: components organized in layers and each depends only on the next layer. Example: Presentation, Business, Data layers.
- Event-based: producers publish events, and consumers register for and consume them through event distribution. Example: GUI event handling.
- Pipes and filters: filters do the computation and data flows through pipes (streams). Example: `ls -l | grep "Aug" | sort | more`.

**Q13**
- Strategy: defines a family of interchangeable, encapsulated algorithms so the algorithm varies independently of clients. Benefits: new strategies can be added without changing Context, there are no complex conditionals, and algorithms can be swapped at runtime. Liabilities: a common interface is hard to define, and there are more objects.
- Template Method: defines the skeleton of an algorithm and defers some steps to subclasses. Benefit: code reuse and less duplication. Liability: subclass writers must know which operations to override.
- Difference (any one): Strategy uses composition/delegation and can change at runtime. Template Method uses inheritance and is fixed at compile time.

**Q14**
- Single Table: one table for the whole hierarchy. Advantages: no joins, and refactoring fields does not change the DB. Disadvantages: irrelevant/wasted columns, and the table may grow too large.
- Class Table: one table per class. Advantages: no wasted space, and the mapping is straightforward. Disadvantages: joins or multiple queries are needed, and refactoring changes the DB.
- Concrete Table: one table per leaf class. Advantages: self-contained tables, and no joins. Disadvantages: data redundancy, and a superclass field change requires changing every table.

**Q15** (any three, 1 mark each, for each part)
- (a) Learnability, user familiarity, consistency, minimal surprise, recoverability, user guidance, user diversity. Each needs a correct explanation.
- (b) Question-answer, direct manipulation, menu selection, form fill-in, command language, natural language. Each needs a correct explanation.

---

## 4. CO-Question Mapping

| Question | Marks | CO1 | CO2 | CO3 | CO4 | CO5 | Bloom |
|---|---|---|---|---|---|---|---|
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

### Marks per CO

| CO | Section A | Section B | Total | % |
|---|---|---|---|---|
| CO1 | 3 | 6 | 9 | 22.5% |
| CO2 | 2 | 6 | 8 | 20% |
| CO3 | 2 | 6 | 8 | 20% |
| CO4 | 2 | 6 | 8 | 20% |
| CO5 | 1 | 6 | 7 | 17.5% |
| **Total** | **10** | **30** | **40** | **100%** |

### Bloom's Taxonomy Distribution

| Level | Domain | Marks | % |
|---|---|---|---|
| L1 Remember (Knowledge) | Cognitive | 10 | 25% |
| L2 Understand (Comprehension) | Cognitive | 30 | 75% |
| L3-L6 | n/a | 0 | 0% |

---

## 5. BNQF Alignment Note

The paper assesses the *Knowledge and Understanding* descriptor of the BNQF. Learners recall facts and concepts (Section A) and explain principles, patterns and techniques in their own words (Section B). Higher-order skills (application, analysis, design) are not assessed here. They can be covered in assignments, lab work or a project.
