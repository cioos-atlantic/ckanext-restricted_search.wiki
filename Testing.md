Page is tested for the most recent development update

## **Data**

- **Do the fields show up on the manage dataset page**
	- **Are they viewable**
	- **Are they editable**
	- **Is the data entered saved to CKAN**
- **Are the fields viewable on the main dataset page**
- **Can they be harvested**
- **Are they entered into Neo4j after being added (VITALITY Plugin)**
- **Can datasets have EOVs marked as both open and restricted**
- **Can datasets have keywords marked as both open and restricted**

## **Searching**
- **Does the restricted search option come up when selecting an EOV or keyword**
- **Is the restricted search hidden when an EOV or keyword is not selected**
- **If the EOV or keyword is removed from the filter query, does the restricted search still appear**
- **Does clicking on it add the restricted search parameter to the query**
- **When selecting a keyword and performing a restricted search, do datasets marked with the restricted keyword appear**
- **When selecting an EOV and performing a restricted search, do datasets marked with the restricted EOV appear**
- **When searching for multiple keywords and EOVs at once, does the restricted search option still appear**
- **When searching multiple keywords/EOVs at once, are datasets with at least one restricted hidden**
- **When restricted searching multiple keywords/EOVs at once, do datasets tagged with at least one restricted appear**

## **Harvesting**

For changes to take effect for the harvester ckan and ckan_fetch_harvester must both be restarted

- **Are custom fields (restricted EOV and keywords) harvested?**
	- **Does this include CKAN-to-CKAN**
	- **Does this include coming from the XML**
	- **Does this include when they are hidden by the VITALITY plugin**
	- **Does this include when the harvesting CKAN doesn't have the plugin installed**
	- **Does this include when the fields are empty or null valued**