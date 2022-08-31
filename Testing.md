Page is tested for the most recent development update

## **Data**

- **Do the fields show up on the manage dataset page**
	- **Are they viewable**
		- Yes, provided that the CKAN instance is using the schema provided with the plugin
		- In the future, the schema changes may be combined with the existing installation
	- **Are they editable**
		- Yes
	- **Is the data entered saved to the database**
		- Yes

- **Do they show up on the dataset page**
	- Yes
- **Can they be harvested**
	- Yes, though without the plugin they may not show up on the CKAN performing the harvesting
- **Are they entered into Neo4j after being added (VITALITY Plugin)**
	- Untested
- **Can datasets have EOVs marked as both open and restricted**
- **Can datasets have keywords marked as both open and restricted**

## **Searching**
- **Does the restricted search option come up when selecting an EOV or keyword**
	- Yes
- **Is the restricted search hidden when an EOV or keyword is not selected**
	- Yes
- **If the EOV or keyword is removed from the filter query, does the restricted search still appear**
	- Yes. Though it does not affect the results of the search it may be clear to find a way to remove the query addition for user clarity.
- **Does clicking on it add the restricted search parameter to the query**
	- Yes
- **When selecting a keyword and performing a restricted search, do datasets marked with the restricted keyword appear**
	- Yes
- **When selecting an EOV and performing a restricted search, do datasets marked with the restricted EOV appear**
	- Yes
- **When searching for multiple keywords and EOVs at once, does the restricted search option still appear**
	- Yes
- **When searching multiple keywords/EOVs at once, are datasets with at least one restricted hidden**
	- Yes
- **When restricted searching multiple keywords/EOVs at once, do datasets tagged with at least one restricted appear**
	- Yes

## **Harvesting**

For changes to take effect for the harvester ckan and ckan_fetch_harvester must both be restarted

- **Are custom fields (restricted EOV and keywords) harvested?**
	- **Does this include CKAN-to-CKAN**
		- Yes
	- **Does this include coming from the XML**
		- Untested
	- **Does this include when they are hidden by the VITALITY plugin**
		- No. No harvest for the fields is expected per VITALITY plugin design
	- **Does this include when the harvesting CKAN doesn't have the plugin installed**
	- **Does this include when the fields are empty or null valued**
		- No