# How to implement changes in Hermes

Hermes is a complex project. Changing something in Hermes is not easy, but quite possible. The following instructions will guide you through the steps necessary to do that. 

## Read the paper

Initially, you might want to re-read the scientific paper accompanying Hermes to understand that all its functions and models are interconnected.

## When changing data structures, change them everywhere 

All the data structures used in Hermes are aimed at implementing the current Hermes architecture.
If you want to extend or change one or more structure, don't forget to change its implementation and the implementation of the component that uses the changed structure. In most parts of Hermes, you should use object-oriented approach for implementation of components. 

???That do more simple to find and change all necessary part of Hermes after changing some part of it.???    
Even though Hermes is written using C (not an OOP language), we try to use the OOP approach everywhere. This is why, as a rule, declaration of data structures is logically (and often also physically) located "close" to the logic that uses them. 

## Processes can be changed discretely 

All the processes in Hermes are separated into different functions and primitives and can be changed independently if the interface remains unchanged. If the interface changes, the necessity to check and change all the parts it is using will arise.