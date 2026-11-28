# Blooms-Taxonomy-Ans
# Class Test: Software Design: Answers

| | |
|---|---|
| **Name** | Tafsir |
| **Student ID** | IT24059 |
| **Course** | Software Development and Project Management (ICT 3108) |
| **Topic** | Software Design |
| **Full Marks** | 40 |

---

## Section A: Short Questions

### Q1. Define coupling and cohesion. [2]

- **Coupling** is the degree of interdependence between modules. It measures how strongly one module relies on the internals of another. Low coupling is desirable.
- **Cohesion** is the degree to which the elements inside a single module belong together and serve one well-defined purpose. High cohesion is desirable.

### Q2. What does the CK metric CBO measure? [2]

**Coupling Between Object classes (CBO)** counts the number of other classes to which a class is coupled. A class is coupled to another when it uses that class's methods or instance variables, or vice versa. A high CBO means lower reusability, harder testing and harder maintenance.

### Q3. List four architectural styles. [2]

1. Layered architecture
2. Client-Server
3. Model-View-Controller (MVC)
4. Pipe-and-Filter

(Others: Repository/Blackboard, Microservices, Event-Driven, Peer-to-Peer.)

### Q4. State the intent of the Singleton pattern. [2]

Singleton **ensures that a class has only one instance and provides a global point of access to it.**

### Q5. What is an Identity Field in object-relational mapping? [2]

An **Identity Field** (Fowler) saves the database primary key of a row inside the in-memory object. This lets the object be tied to its database row, so it can be loaded, updated and saved correctly, and keeps object identity consistent with the database.

---

## Section B: Descriptive Questions

### Q6. Modularity, abstraction, information hiding; why low coupling and high cohesion indicate a good split [6]

**Modularity.** The system is divided into separate, named components (modules). Each can be designed, developed, tested and changed largely independently. This manages complexity ("divide and conquer"), supports parallel work and eases maintenance.

**Abstraction.** Focusing on the essential characteristics of something while ignoring unnecessary detail. A module is described by *what* it does (its interface or contract), not *how* it does it. Examples are procedural abstraction (a function name) and data abstraction (an abstract data type or class).

**Information hiding** (Parnas). Each module hides its design decisions, especially those likely to change, behind a stable interface. Other modules cannot depend on the internals, so changes inside a module do not ripple through the system.

**Why low coupling and high cohesion indicate a good split:**

- *High cohesion* means every module does one logical job and its parts are closely related. Modules are therefore easy to understand, reuse and test.
- *Low coupling* means modules depend on each other only through narrow, stable interfaces. A change in one module rarely forces changes in others, which reduces ripple effects and bugs.
- Together they mean the boundaries follow natural responsibilities. Related things stay together and unrelated things are kept apart. This makes the system easier to maintain, extend and understand, and reflects good use of modularity and information hiding.

### Q7. LCOM, WMC and RFC; meaning of LCOM2 near 0 [6]

**WMC (Weighted Methods per Class).** The sum of the complexities of all methods in a class. If every method has weight 1, it is simply the number of methods. A high WMC means the class is complex, more error-prone, has greater impact on subclasses and is harder to reuse and maintain.

**RFC (Response For a Class).** The size of the response set: the number of methods in the class plus the distinct methods of other classes that can be invoked in response to a message to an object of the class. A high RFC means higher complexity, more coupling and harder testing and debugging.

**LCOM (Lack of Cohesion of Methods).** Measures how dissimilar the methods of a class are, based on which instance variables they use.
- LCOM1 (CK): let P = number of method pairs that share *no* instance variables and Q = number of pairs that share at least one. LCOM = P − Q if P > Q, otherwise 0.
- LCOM2 (normalised variant): 1 − (sum of the number of methods accessing each attribute) / (methods × attributes), giving a value between 0 and 1.
- A high LCOM means the methods are unrelated, so the class is not cohesive and probably should be split.

**LCOM2 close to 0:** the class is **highly cohesive**. Its methods mostly work on the same instance variables, so it represents a single concept or responsibility. This is a good design and the class should not need to be split.

### Q8. MVC style and how it differs from Layered style [6]

**MVC** separates an interactive application into three parts:

| Part | Role |
|---|---|
| **Model** | Holds the application data and business logic/state. It is independent of the user interface and notifies its views when it changes. |
| **View** | Presents the model's data to the user (the display or output). Several views can show the same model. |
| **Controller** | Receives user input (clicks, requests), interprets it, and updates the model and/or selects the view. It mediates between user and model. |

*Flow:* the user acts on the Controller, the Controller updates the Model, and the Model change is reflected in the View.

**Difference from the Layered style:**

| MVC | Layered |
|---|---|
| Divides by *responsibility* (data, display, input) | Divides into hierarchical *levels of abstraction* |
| Components interact in a triangular, cooperative way, with the View observing the Model | Each layer uses only the layer directly below it, so dependency is strictly one-directional (top to bottom) |
| Targets user-interface applications | General-purpose structure (e.g. presentation, business, data layers) |
| Supports multiple views of the same data | Supports replacing a layer and reuse of lower layers |

### Q9. Strategy pattern [6]

**Intent.** Define a family of algorithms, encapsulate each one, and make them interchangeable. Strategy lets the algorithm vary independently of the clients that use it.

**Participants:**
- **Strategy**: the common interface (abstract class or interface) declaring the operation all algorithms support.
- **ConcreteStrategy**: classes that implement the Strategy interface, each with a different algorithm (e.g. different sorting or payment methods).
- **Context**: is configured with a ConcreteStrategy object, keeps a reference to a Strategy, and calls its algorithm through the Strategy interface. It delegates the work instead of implementing it.

**Benefit:** algorithms can be swapped at run time and new ones added without modifying the Context (Open/Closed principle). It also removes large conditional (if/switch) statements.

**Liability:** clients must know the differences between strategies in order to choose the right one. It also increases the number of classes/objects, and there is communication overhead because the Strategy interface must suit all ConcreteStrategies.

### Q10. Single Table Inheritance vs Class Table Inheritance [6]

| | **Single Table Inheritance (STI)** | **Class Table Inheritance (CTI)** |
|---|---|---|
| **Idea** | The whole hierarchy is stored in **one table** with columns for all classes plus a type column | **One table per class** in the hierarchy; each table holds only that class's own fields, linked to its parent by a key |

**Single Table Inheritance**

*Advantages*
1. Simple, with only one table to manage.
2. No joins are needed to load an object, so retrieval is fast.
3. Moving fields up or down the hierarchy requires no table changes.

*Disadvantages*
1. Wasted space: many columns are NULL for rows that do not use them.
2. The table can become very large and a bottleneck, and column names across subclasses can clash.
3. The database cannot enforce NOT NULL on subclass-specific fields, so there is less integrity.

**Class Table Inheritance**

*Advantages*
1. The tables are normalised, with no wasted NULL columns, so storage is efficient.
2. The database structure mirrors the class hierarchy, making the mapping clear and easy to understand, and integrity constraints can be applied per class.
3. Relationships can link to any class at the appropriate level of the hierarchy.

*Disadvantages*
1. Loading an object requires **joins** across several tables, so performance is slower.
2. Refactoring (moving fields between classes) requires changing the table structure.
3. The supertype table can become a bottleneck because it is accessed on every access to any subclass.

---

## References

- Pfleeger, *Software Engineering: Theory and Practice*
- Sommerville, *Introduction to Software Engineering*
- Gamma et al., *Design Patterns: Elements of Reusable Object-Oriented Software* (GoF), 1995
- Fowler, *Patterns of Enterprise Application Architecture*
- Chidamber and Kemerer, *A Metrics Suite for Object Oriented Design*
