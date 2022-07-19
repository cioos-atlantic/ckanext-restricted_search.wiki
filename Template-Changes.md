## Templates

The restricted search plugin changes the following template blocks

`scheming/package/read.html`

    `block package_tags`

    `block package_notes`

`snippets/package_item.html`

    `block heading_private`

`snippets/search_form.html`

    `block search_facets`

    `block search_sortby`

If any other plugins utilize these blocks, place this plugin earlier in the plugins list in the proudction.ini/ckan.ini configuration file.