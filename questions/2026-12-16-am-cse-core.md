# 2026-12-16 AM — CSE Core (Medium)

## Question
In object-oriented design, what are the key differences between inheritance and composition, and when would you choose composition over inheritance to model a relationship? Provide a concrete example to illustrate your choice.

## Hint
Consider how changes in the base type propagate to subclasses versus how a component can be swapped out without affecting the containing class.

## Answer
Inheritance establishes an "is-a" relationship: the subclass automatically inherits the interface and implementation of its superclass, which is convenient for polymorphism but couples the subclass tightly to the superclass. Composition establishes a "has-a" relationship: the containing class holds a reference to a component object and delegates operations to it, allowing the component to be swapped or modified independently of the container. You choose composition when you need to vary behavior at runtime, when the relationship is not a true subtype relationship, or when you want to avoid the fragile base class problem. For example, a Car class can be composed of an Engine object; swapping a PetrolEngine for an ElectricEngine changes the car’s behavior without requiring inheritance hierarchies for each engine type, keeping Car implementation independent of engine specifics.
