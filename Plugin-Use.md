## Overview

The restricted search / restricted EOV & keyword plugin is an extension to CKAN (>2.9) based on the[ CIOOS-SIOOC CKAN fork](https://github.com/cioos-siooc/ckan).

The plugin adds two new metadata fields for datasets; Restricted Keywords and Restricted EOVs. These two fields act similar to the standard keywords and EOVs, but are used as a notation so the user knows the data involved with those categories is restricted in some form. The plugin also allows for including/excluding datasets with restricted attributes while searching for keywords and EOVs. 

## Fields

Restricted keywords and EOVs can be found on the dataset page below their non-restricted counterparts 

Restricted keywords will be placed in their own tag box. Labels indicating the type of keyword will be placed above each box. If a dataset doesn't have any restricted keywords the default view will be used (one box, no label)

> ![image](https://user-images.githubusercontent.com/23728503/180457524-c13bc0aa-c8cc-477a-a035-a3f46b6ed159.png)

EOVs will similarly appear below their open counterpart. If a dataset doesn't have any restricted EOVs the lower field will not appear and the default view will be used

> ![image](https://user-images.githubusercontent.com/23728503/180457981-ff2acd4b-e63a-4366-9d7e-0e07f069b10a.png)

## Searching

Restricted EOV and keyword searching takes place on the dataset page of a CKAN site. With the plugin installed the standard dataset view remains unchanged from the base CKAN styling.

> ![image](https://user-images.githubusercontent.com/23728503/180068250-1a631db4-227d-4aac-b036-87d2c40c8328.png)

***

To perform a restricted search, either a keyword or an EOV must be selected from the facet menu (or on one of the clickable tags from a dataset page

> ![image](https://user-images.githubusercontent.com/23728503/180068384-c412a7e4-76fb-466e-b069-01769071c6eb.png)

> ![image](https://user-images.githubusercontent.com/23728503/180302456-29b1bd03-1db2-4c55-9e94-0dd740f5aaab.png)


***

Once a keyword or EOV has been selected, the page will reload and there will be a link at the top of the page labeled 'Show entries with restricted records'

> ![image](https://user-images.githubusercontent.com/23728503/180068584-ae0fb6cb-ad6d-4a47-a425-27d5a23eb561.png)


***

After clicking on the link, the page will update and now will include a modifier shown as 'Restricted Search: enabled'. This modifier has CKAN also search through the restricted metadata fields for matches of the data contained in the unrestricted keyword and EOV fields.


If the user wishes to hide the datasets with fields tagged as restricted, they can click on the 'Hide entries with restricted records' link that appears where the old 'Show entries' link was previously 

> ![image](https://user-images.githubusercontent.com/23728503/180068694-a90a9df4-5991-4317-8443-241bf6bbbe46.png)


***

Datasets that are returned as a result of the restricted search are tagged with a [Restricted] tag. In the case that multiple keywords or EOVs are being searched, as long as at least one of them is restricted this tag will appear

> ![image](https://user-images.githubusercontent.com/23728503/180284502-17eecc7d-fb15-4c77-86f8-fa477980dbd5.png)

