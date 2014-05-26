# design principles to be iai

## Principles of design principles (READ)

Keep in mind the foundation and goals of design principles for defining
the design principles.

### Research and rely on the software community experience

Be aware of the principles that are the foundation of the disciplines that
programming languages were derived around, and especially of the experience
from years of research by the sofware development community.

### Extract conclusions thoroughly

Do a granular research and **don't put just a link**, principles must be
reasoned. That said, links to historically relevant articles are a must for
future awareness. Condense the basics while providing references to deep
into the concepts is the key to introduce the system.

### Availability to improve continuously

Every principle should be reviewed often, without being afraid of changing
it. Like experience evolves, knowledge also evolves, like the whole software
community evolves. That said, this principles should not change, except on
major releases, to keep consistency.

### Defend against bad design

The design principles must be a tool to detect bad designs, a guide to
measure the strongness or weakness of designs. That's the key to anticipate
and avoid future maintainability troubles.


## Follow the principles of Object Oriented Design

These principles expose the dependency management aspects of OOD. Poor
dependency management leads to code that is hard to change, fragile, and
non-reusable. When dependencies are well managed, the code remains flexible,
robust, and reusable. So dependency management, and therefore these principles,
are at the foudation of the -ilities that software developers desire.

The concept of **builder** will be used to refer to *an extensible object for
creating objects, being an object a variable, function, or data structure*, in
contrast to the historically used *class* concept which assumes the language
implements classes by itself. Alternatively, the *class* concept  may be used
as it is the de-facto standard, but apply it as being semantically equivalent
to **builder**.

### The five principles of builder design (SOLID)

These principles govern the *micro-structure* of object-oriented applications.

|   |              Name                 |                     Statement                                         |
|:-:|-----------------------------------|-----------------------------------------------------------------------|
|SRP|The Single Responsibility Principle| A builder should have one, and only one, reason to change.            |
|OCP|The Open Closed Principle          | You should be able to extend a builder behavior, without modifying it.|
|LSP|The Liskov Substitution Principle  | Derived builders must be substitutable for their base builders.       |
|ISP|The Interface Segregation Principle| Make fine grained interfaces that are client specific.                |
|DIP|The Dependency Inversion Principle | Depend on abstractions, not on concretions.                           |

### The six principles about package design

These principles govern the *macro structure* of **large** object-oriented
applications.

### Package cohesion

This principles tell us what to put inside packages

|   |              Name                     |                     Statement                         |
|:-:|---------------------------------------|-------------------------------------------------------|
|REP|The Release Reuse Equivalency Principle| The granule of reuse is the granule of release.       |
|CCP|The Common Closure Principle           | Builders that change together arepackaged together.   |
|CRP|The Common Reuse Principle             | Builders that are used together are packaged together.|

### Loose coupling

This principles refer to the couplings between packages, and metrics that
evaluate the package structure of a system to determine it quality.

|   |              Name                  |                     Statement                        |
|:-:|------------------------------------|------------------------------------------------------|
|ADP| The Acyclic Dependencies Principle | The dependency graph of packages must have no cycles.|
|SDP| The Stable Dependencies Principle  | Depend in the direction of stability.                |
|SAP| The Stable Abstractions Principle  | Abstractness increases with stability.               |

