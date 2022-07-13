**Changes to restricted EOV and keywords**

Page is tested for the most recent development update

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
- **Are they entered into Neo4j after being added**

**Harvesting**

- **Are elements that are supposed to be hidden obscured from the harvest?**
	- **If visibility is updated will the harvesting CKAN change too?**
		- **If one field is changed, do the rest as well?**
- **Are custom fields (restricted EOV and keywords) harvested?**
	- **Does this include coming from the XML as well as CKAN-to-CKAN**
	- **Does this include when they are hidden by the VITALITY plugin**
	- **Does this include when the harvesting CKAN doesn't have the plugin installed**
	- **Does this include when the fields are empty or null valued**

**Searching**
- **Does the restricted search option come up when selecting an EOV or keyword**
	- **Does clicking on it add the restricted search parameter to the query**