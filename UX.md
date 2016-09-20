
Hoover UX redesign

## Features:
- detect language of document
- identify money related terms: IBAN, sum of money (USD, CHF, EUR etc)
- identify address and related terms: telephone, website, email other contact info
- higher-order search: define lists of names, internally or externally (e.g. gist), do batch searches or matrix searches
- (using annotations highlight?) one click to push entities from findings into lists of names for later batch / matrix searches  
- have a match-making algorithm across such lists and findings to alert users when they find same entities
- Entities Extraction and categorization for diagrams, statistics ?

## UI/UX:
- search results - tree view
- search results - flag documents with annotations
- connections diagram on selected results, where relevant [like in the case of 20 MoF pdfs that contain companies of the same person]
- admin interface to manage collections and user/group access to them (we already have it: django admin)

## UI/UX (after screenshare with Stefan)
- Automatically refresh when choosing to display a certain number of results
- Users should be able to select text in the Search Results (now we use mouse over)
- 2 column layout: left - search results, right - preview
- A report button for "Page not found"
- File tree in order to see where the document comes from and also browse directories
- Stable MD5/URL for every result
- A clipboard for notes, lists (maybe Gist?)
- Sort by: Relevance, Language, Date
- Remove File Size from filters and search results details
- Document ID - less important - the document version is more important
- To be able to see document similarity, signal how many duplicates
- Batch search with lists that you can save and personalize
- To mention how many times a search term appears in a document
- Collection details - how many times it was accessed, at what hour, what owner, a way to signal limited access
- Mention number of documents in each collection
- Index date -> Creation Date
- When hovering over a search result - show if it was annotated, download button, copy link

## UI/UX (mgax ideas)
- Just above the list of search results, show charts with breakdown by filetype, language, time histogram, duplicates; click on a chart to narrow down the search
- Externally manage the list of ususal suspects / fucklist / saved searches; once we understand how it can be used, if the flow becomes tedious, we can think about storing them internally.

## User management and assistance  
- onboard, password & tokens reset
- automatic reply message from support@hoover for heads-up on when the reply is coming 
- maintainance page 

## Security 
- penetration test ?
- Django, how safe are the access rights across collections with different group rights 