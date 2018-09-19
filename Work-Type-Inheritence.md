### Archetypes
At IU we want to be able share behaviors of closely related things, which implies the need for specialties of common work types.  Currently you can easily create new work types in Hyrax via a Rails generator, but ideally you should also be able to say it is 'a kind of' an existing work type, thus allowing a hierarchy of inheritance.   

To support this, Catorax adds the concept of "archetypes". An archetype is a work type that has its specialty behaviors coded in mix-in modules that can be included into other work types. To be able to create a work type based on an archetype, the Hyrax generator was overridden to add the ability to pass an archetype name as an option and subsequently inject its behaviors into the work type's resulting classes. Also, the generator can create a new archetype and templates of its mix-in modules.

Usage:

You can create a new archetype with the `--archetype` flag with no value supplied. This creates the named work type and then asks if you want to promote it to an archetype:
```
rails g hyrax:work AnotherWork --archetype
```

If you supply a value to `--archetype` it creates a new work type and then injects the module mixins of the named archetype into the named work type:
```
rails g hyrax:work MoreWork --archetype AnotherWork
```
Of course, this is only useful if developers add useful behaviors to the resulting mix-in modules. For example, an archetype called Image might have additional metadata and presenter behaviors that are specific to providing a specialty user experience for images.