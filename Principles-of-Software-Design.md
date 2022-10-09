# Principles of Good Software Design

## Simplicity

The most crucial principle is keeping things simple.

* Hide Complexity and Build Abstractions. Strive for local simplicity. Local simplicity is achieved by ensuring that you can look at any single class, module, or application and quickly understand what its purpose is and how it works.

* Avoid Overengineering. Ask yourself, "What tradeoffs am I making here?", "Will I need this?" and work closely with the business stakeholders to better understand the most significant risks and unknowns.

* Try Test-Driven Development (TDD)
> TDD is a set of practices where engineers write tests and then implement the actual functionality. Since this method asks developers to write tests first, they tend not to add unnecessary functionality, as it would require them to write tests. These tests can also serve as documentation, showing you how the code was meant to be used and the expected behavior.

## Loose Coupling 

> Coupling measures how much two components know about and depend on one another. The higher the coupling, the stronger the dependency. Loose coupling is a situation where different components know as little as necessary about each other.

* High coupling means that changing a single code requires you to inspect multiple parts of the system in detail. The higher the overall coupling, the more unexpected the dependencies and the higher chance of introducing bugs.
* Low coupling promotes keeping complexity localized. Multiple engineers can work on your system independently by having parts of your system decoupled.
* Decoupling on a larger scale can mean having multiple apps, with each one focused on a limited functionality.

### Promoting Loose Coupling

Since applications are often developed and deployed by different teams, modules should be independent enough for multiple teams to work on them in parallel. If you do not feel confident in another team taking ownership of a certain module, it is likely too tightly coupled with the rest of the application.

In OOP languages, you can promote low coupling by the correct use of public, protected, and private keywords. You want to declare as many private and protected methods as possible. This ensures more logic remains hidden from the outside world. Hiding details is a great way to reduce coupling and promote simplicity. The less access other classes have to your class, the less aware they are of how the class does its job. Private methods can be refactored and modified easily as you can be confident that they can only be called by the same class.

> When writing code, be stingy. Share only the absolute minimum of information and functionality that satisfied the requirements. Sharing too much too early increases coupling and makes changes more difficult in the future. This applies to every level of abstraction,  whether class, module or application. 

### Avoiding Unnecessary Coupling

## Don't Repeat Yourself (DRY)

There are a number of reasons developers repeatedly waste time:

* Following an inefficient process
* Lack of automation
* Not invented here, aka reinventing the wheel
* Copy/Paste Programming
* I won't need it again, so let's hack it quickly.

## Coding to Contract

Coding to contact (or coding to the interface) is a design principle where we decouple clients from providers.

> A contract is a set of rules that the provider of the functionality agrees to fulfill. It defines a bunch of things that clients of the code may assume and depends upon. It dictates how a piece of software can be used and what functionality is available, but does not require clients to know how this functionality is implemented.

## Draw Diagrams

Diagrams are a useful means of conveying a system design.

### Use Case Diagram

A simplified map defining who users of the system are and what operations they need to perform. Use case diagrams are not connected with technical solutions, but with business requirements and are a great way to distill key facts about both new features and those business requirements. 

[[/Images/use_case_diagram.png|Use Case Diagram]]

### Class Diagrams

Class diagrams present the structure of individual modules. A class diagram typically includes interfaces, classes, key method names, and relationships between different elements. Class diagrams are good for visualizing coupling, as each class becomes a node of a diagram.

[[/Images/class_diagram.png|Class Diagram]]

By drawing a class diagram, you can immediately see which classes are highly coupled. The more lines that connect to each node, the more dependencies the node has.

### Module Diagram

Similar to class diagram, but more higher level and abstract. Display structure and dependencies but not the details of each class.

[[/Images/module_diagram.png|Module Diagram]]

## Single Responsibility

Single responsibility at its core says your classes should have one single responsibility and no more. This greatly reduces complexity and reduces coupling.

## Open-Closed Principle

The principle is about creating code that does not have to be modified when requirements change or when new use cases arise. Open-Closed stands for 'open for extension and closed for modification.'

## Design for Self-Healing

You want to design systems for high availability and to self-heal. This means that even if some parts of the systems are facing some partial failure, the system should be resilient to not affect the behavior that the client expects.

> A highly available system is a system that is expected to be available to its clients most of the time. Highly available systems are measured using the 'number of nines.' We say a system with 2 nines is available 99 percent of the time, translating to rougly 3.5 days (365 days in a year * 0.01 = 3.65 days) per year. In comparison, a system with availability of 5 nines would be available 99.999 percent of the time, which makes it unavailable only five minutes per year.

Netflix's reliability engineers have a system that they dub the 'Chaos Monkey'. Netflix reliability engineers decided that the best way to prove that the system can handle failures is ot actually cause them on an ongoing basis and observe how the system responds.

Another high availability concept is called Crash-Only. This method says the system should always be ready to crash, and whenever it reboots, it should be able to continue to work without human interaction. This means the system needs to be able to detect its failure, fix the broken data if necessary, and start work as normal.

Continuously testing different failure scenarios is a great way to improve the resilience of your system and promote high availability. In practice, ensuring high availability is mainly about removing single points of failure and graceful failover.

> Single point of failure is any piece of infrastructure that is necessary for the system to work properly. 

**Redundancy** is having more than one copy of each piece of data or each component of the infrastructure. Should one of the copies fail, your system can use the remaining clones to serve client's requests.

**Self Healing** is a property that goes beyond graceful failure handling. It is the ability to detect and fix problems automatically without human intervention.