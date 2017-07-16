# How to implement changes in Hermes

Suppose you want to change something. In a complex project like Hermes, it isn't so easy. 

## Paper

Initially, you might want to re-read the paper to understand that all functions and models are interconnected.

## When changing data structures, change them everywhere. 

All used in hermes data structures are point to realize current hermes architecture. Extending and changing one or more of structures need to change it implementation and implementation of component that use changed structure. In most parts hermes use object-oriented approach for component implementation. That do more simple to find and change all necessary part of hermes after changing ssome part of it.    

## Processes can be changed discretely. 

All processes in hermes is separated to different functions and primitives and can be changed independently if interface will not changed. If interface changing happens there is necessity to check and change all it using parts.