Overall architecture
====================

The framework is set up to be lightweight, you basically need an OCSApplicationContext
which serves as the container of the managed objects. To register managed objects in this
container, the application context uses an OCSConfigurator instance. The OCSConfigurator
is responsible for creating OCSDefinitions, which describe the objects you want to put
under the application context's control.

At the moment, Reliant identifies two types of objects: singletons and prototypes. (*These
names are taken from the well know [design patterns](http://en.wikipedia.org/wiki/Software_design_pattern#Classification_and_list)*)

- A singleton is a stateless shared object, which is created only once. Objects created as
singleton should be thread safe! Reliant further identifies eager and lazy singletons.
Eager means that they will be instantiated when the application context boots up, lazy
means they will be instantiated *Just-in-Time*, when they are requested.

**Remark:** For iOS, Reliant also reacts to memory warnings, by clearing it's singleton
scope. In this case, all singletons become lazy singletons and will be initialized again
when requested.

- A prototype will be created each time it is requested from the application context. Be
carefull though! If you inject a prototype into a singleton, the prototype's livecycle is
bound to the singleton!

Objects are identified by a key and can have aliases, both strings. The framework makes
sure these are unique. Exceptions will be thrown if an attempt is made to add an object
with a non-unique key or alias.

Now let's look at a Quick start example.