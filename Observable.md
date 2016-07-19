`sepia::Observable` is an empty class. It is a common type for components that generate events. It makes it possible to hold a pointer to an event generator (by definition, an observable) without knowing the handlers.

`sepia::SpecialisedObservable` is an abstract class that holds an event handler and an exception handler. It inherits `sepia::Observable`.