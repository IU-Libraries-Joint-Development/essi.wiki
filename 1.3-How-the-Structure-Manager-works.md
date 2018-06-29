This describes the components involved to allow the user to drag and drop pages and sections around to represent structure and then save it to the work resource. The resulting data representing the structure is saved as described [here](https://github.com/IU-Libraries-Joint-Development/pumpkin/wiki/How-Plum-persists-structure-of-member-pages).

The actual post to the controller `/concern/scanned_resources/:id/structure` with the resulting data happens [here](https://github.com/IU-Libraries-Joint-Development/pumpkin/blob/d0e720466e85ac0b89fd5497c51b089775ff326b/app/assets/javascripts/structure_manager.es6#L67).

Example of JSON data representing logical order that is posted:

```{"nodes":[{"label":"Front matter","nodes":[{"proxy":"tj6731378c"},{"proxy":"t6q182k16k"},{"proxy":"t3f4625410"}]},{"proxy":"tdb78tc03k"},{"label":"Section 1","nodes":[{"proxy":"tdf65v787x"},{"proxy":"t6d56zw60x"},{"proxy":"t7h149p86f"}]},{"proxy":"t6d56zw617"}],"label":"Logical"}```

Views:
* https://github.com/IU-Libraries-Joint-Development/pumpkin/blob/master/app/views/curation_concerns/base/structure.html.erb
* https://github.com/IU-Libraries-Joint-Development/pumpkin/blob/master/app/views/curation_concerns/base/_structure_node.html.erb

Javascript:
* https://github.com/IU-Libraries-Joint-Development/pumpkin/blob/master/app/assets/javascripts/structure_manager.es6
* https://github.com/IU-Libraries-Joint-Development/pumpkin/blob/master/app/assets/javascripts/structure_parser.es6

Stylesheets:
* https://github.com/IU-Libraries-Joint-Development/pumpkin/blob/master/app/assets/stylesheets/components/structure_editor.scss