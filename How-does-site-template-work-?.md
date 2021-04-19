Example of a page.
A user creates a page with id 1984. Then this page is being customized with NB and published.
- it populates a new entry in the local skope index option array : `$nb_posts_index[NIMBLE_OPT_PREFIX_FOR_SEKTION_COLLECTION . $skope_id] = (int)$custom_post_id;`
- It creates a "skoped" post with post type `nimble_post_type` and named **nimble__skp__post_page_{incremental_id}**.
- It generates a css stylesheet in wp-content/uploads/nimble_css/skp__post_page_{incremental_id}.css

The content of the skoped post is a json, sanitized and serialized before being saved in DB.
The content is typically structured as follow :  
```PHP
[ 
'collection' => [], 
'local_options' => [], 
'fonts' => [],
'__inherits_group_skope_tmpl_when_exists__' => false //<= this property has been added when implementing the site templates
];
```

Property '__inherits_group_skope_tmpl_when_exists__'  is added to local skope only ( not global ). It is used by NB to state if a given skope inherits or not its group skope.

On front, the local NB sections are displayed if property '__inherits_group_skope_tmpl_when_exists__'  is false.
For retro-compat, when the property was not saved in DB, we check the existence of the property. If it does not exist, then we can assume the skope post has been created before site template implementation, and then NB will not use the group site template for this local skope.

Now let's say that the user set a group site template for all pages in the customizer > global options > site templates.
NB will create a new "skoped" post with post type `nimble_post_type` and named **nimble___skp__all_page.**
When page id 1984 previously created loads on front, NB detects that it's been locally customized ( see `function sek_local_skope_has_been_customized()` ), and therefore it won't attempt to inherit the group skope template.

Now the user decides to reset its local customizations for page 1984. When the preview is refreshed, the user will see the inherited group page template. If user doesn't start new customizations and publishes now, NB will see that the local skope is not customized, with property '__inherits_group_skope_tmpl_when_exists__' set to true, and won't save the local skope post. Instead, the previous skope post and the associated stylesheet will be removed + the skope index option will be updated as well. ( see `Nimble_Collection_Setting` Class )
