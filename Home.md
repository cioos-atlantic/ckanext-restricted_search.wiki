Welcome to the restricted_search plugin for CKAN wiki!

This wiki will contain a variety of useful information for the plugin

## Description

The restricted search / restricted EOV & keyword plugin is an extension to CKAN (>2.9) based on the [CIOOS-SIOOC CKAN fork](https://github.com/cioos-siooc/ckan).

The plugin adds two new metadata fields for datasets; Restricted Keywords and Restricted EOVs. These two fields act similarly to regular keywords and EOVs, but are used as a notation so the user knows the data involved with those categories is restricted in some form.

The plugin also allows for including/excluding datasets with restricted attributes while searching for those attributes in the non-restricted fields. For example, when doing a search for 'Sea Surface Temperature' the user is able to exclude datasets that have restricted data around 'Sea Surface Temperature' (default option) or to include those restricted datasets in the search.

## Plugin Installation and Setup

See the [readme](https://github.com/cioos-atlantic/restricted_search/blob/main/README.rst) for instructions