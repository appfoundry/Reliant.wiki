Welcome to the Reliant wiki!

Reliant is a Dependency Injection ([DI](http://martinfowler.com/articles/injection.html "Martin Fowler never lies")) 
framework for Objective-C, both for OS X and iOS. Its goal is to make it's use as simple
as possible, while not limiting it's possibilities. It aims to have as little impact as
possible on your project code. It also aims to be loyal to Objective-C's [dynamic](http://stackoverflow.com/questions/125367/dynamic-type-languages-versus-static-type-languages) 
nature.

The motivation for this library came from being used to a highly testable infrastructure
in other languages thanks to DI. Looking at the typical design pattern to solve the loose
coupling problem, the [Abstract Factory pattern](http://en.wikipedia.org/wiki/Abstract_factory_pattern)
is the natural solution. Although factories, in conjunction with mock libraries provide a
fairly nice and testable solution, the pure loose coupling is never reached, since you
still have a dependency to a factory in almost all classes in your project, which is a
rather large footprint. Before starting this library, I looked for opinions about DI in
dynamic languages at the one hand, and in frontend driven solutions at the other hand.
Reliant is an answer to these questions.

**Remark:** at the moment, Reliant is still under construction, and put here for review by the
community. Although we consider the latest version to be pretty complete, there is still
room for improvement. Obviously, since this is open source, do feel free to add your own
insights/ideas/remarks/opinions.

[Overall architecture](https://github.com/mikeseghers/Reliant/wiki/Overall Architecture)
