## Description
The restricted search / restricted EOV & keyword plugin is an extension to CKAN (>2.9) based on the[ CIOOS-SIOOC CKAN fork](https://github.com/cioos-siooc/ckan). 

The plugin adds two new metadata fields for datasets; Restricted Keywords and Restricted EOVs. These two fields act similarly to regular keywords and EOVs, but are used as a notation so the user knows the data involved with those categories is restricted in some form.

The plugin also allows for including/excluding datasets with restricted attributes while searching for those attributes in the non-restricted fields. For example, when doing a search for 'Sea Surface Temperature' the user is able to exclude datasets that have restricted data around 'Sea Surface Temperature' (default option) or to include those restricted datasets in the search.

## Fields

## Searching

![image](https://user-images.githubusercontent.com/23728503/180068250-1a631db4-227d-4aac-b036-87d2c40c8328.png)

![image](https://user-images.githubusercontent.com/23728503/180068384-c412a7e4-76fb-466e-b069-01769071c6eb.png)

Once a keyword or EOV has been selected, the page will reload and there will be a link at the top of the page labeled 'Show entries with restricted records'

![image](https://user-images.githubusercontent.com/23728503/180068584-ae0fb6cb-ad6d-4a47-a425-27d5a23eb561.png)

After clicking on the link, the page will update and now will include a modifier shown as 'Restricted Search: enabled'. This modifier has CKAN also search through the restricted metadata fields for matches of the data contained in the unrestricted keyword and EOV fields.

![image](https://user-images.githubusercontent.com/23728503/180068694-a90a9df4-5991-4317-8443-241bf6bbbe46.png)

If the user wishes to hide the datasets with fields tagged as restricted, they can click on the 'Hide entries with restricted records' link that appears where the old 'Show entries' link was previously 