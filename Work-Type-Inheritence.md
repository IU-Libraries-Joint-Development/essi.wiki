### Archetypes
At IU we want to be able share behaviors of closely related things, which implies the need for specialties of common work types.  Currently you can easily create new work types in Hyrax via a Rails generator, but ideally you should also be able to say it is 'a kind of' an existing work type, thus allowing a hierarchy of inheritance.   

To support this, Catorax adds the concept of "archetypes". An archetype is a work type that has behaviors in mix-in modules that can be included into other work types. To be able to do this conveniently without touching code, the hyrax:work generator was copied and overridden to add the ability to pass the archetype's name as an option and subsequently inject the behaviors of the named archetype to the work type's new classes. Also, the generator can create an archetype and the modules.

Usage:

You can create a new archetype with the `--archetype` flag with no value supplied. This asks if you want to promote the newly created work type to an archetype:
```
rails g hyrax:work AnotherWork --archetype
```

With a value supplied to --archetype; injects the module mixins of the named archetype into the named work type

rails g hyrax:work MoreWork --archetype AnotherWork

Of course, this is only useful if developers add useful behaviors to the modules. For example, a work type called Image might have additional metadata and presenter behaviors codified for a richer user experience than an IR document.