The Samvera community now supports a common gem, iiif_manifest for generation of manifests
* https://github.com/samvera-labs/iiif_manifest

Refactoring the manifest and range builder in Plum might be accomplished by switching out the osullivan/iiif-presentation gem. The logic to retrieve logical order and nodes from persistence might still be the same:
* https://github.com/IU-Libraries-Joint-Development/pumpkin/blob/d0e720466e85ac0b89fd5497c51b089775ff326b/app/services/range_builder.rb#L24

