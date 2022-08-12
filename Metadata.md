What is this page?

# Restricted Keywords
The VITALITY Restricted Search plugin supports datasets that may contain data that are both restricted and open. Some users searching for specific keywords or Essential Ocean Variables (EOVs) may not be interested in seeing restricted datasets and others may want to.

# Keyword Class

Restricted keywords are marked in the underlying XML through the MD_KeywordClass element. The element is composed of a className (restricted) and an ontology listed as CI_Citation. CI_Citation is comprised of two more elements called title (to be determined) and an onlineResource called CI_OnlineResource. CI_OnlineResource has a link to this page explaining the use of the restricted MD_KeywordClass.

___

The structure appears as:

descriptiveKeywords> MD_Keywords

\>keywordClass>MD_KeywordClass

\>\>className

\>\>ontology>CI_Citation

\>\>\>title

\>\>\>onlineResource>CI_OnlineResource

\>\>\>\>linkage

# Use with CKAN

The restricted search plugin uses a harvester that can process the data marked as restricted in the XML and properly create dataset fields in CKAN for the appropriate case (in development)

Without the harvester from the plugin the expected use is that it will just harvest in as a regular keyword or EOV (to be tested)