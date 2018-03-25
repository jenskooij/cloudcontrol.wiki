# DocumentComponent

## Overview
The DocumentComponentis used for retrieving a document, wheter that is through the given uri or be it a static document.

|Sitemap Compatible|Application Compatible|Parameters                                |
|------------------|----------------------|------------------------------------------|
|true              |true                  |`folder, document, documentParameterName` |

## Parameters
### folder
_[Optional]_

The parameter `folder` sets the folder in which the component will look for the document.

### document
_[Optional]_

The parameter `document` sets the document which it should retrieve and make available to the template.

### documentParameterName
_[Optional]_

By default `documentParameterName` is set to "document", meaning that in the template the variable `$document` contains the retrieved document.

## Example sitemap item

Example using the matched uri to select the document. The example below will try to fetch the document with a corresponding path for all request to uri /nl/_path/to/document-name_

|Title      |URL           |Regex|Component        |Template   |Parameters                                |
|-----------|--------------|-----|-----------------|-----------|------------------------------------------|
|Dutch pages|/^\/nl\/(.*)/ |true |DocumentComponent|base       |folder: "pages/dutch/"                    |

Example using a static document, which will fetch the document "My Page" on uri /my-page

|Title      |URL           |Regex|Component        |Template   |Parameters                                |
|-----------|--------------|-----|-----------------|-----------|------------------------------------------|
|My page    |/my-page      |false|DocumentComponent|base       |folder: "pages/"                          |
|           |              |     |                 |           |document: "my-page"                       |
|           |              |     |                 |           |documentParameterName: "myPage"           |

## Parent
[NotFoundComponent](NotFoundComponent)