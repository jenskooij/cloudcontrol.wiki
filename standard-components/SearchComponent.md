# SearchComponent

## Overview
The FormComponent is used for handling a form.

|Sitemap Compatible|Application Compatible|Parameters                              |
|------------------|----------------------|----------------------------------------|
|true              |true                  |`searchParameterName, searchResultsParameterName, ` |

## Parameters

### searchParameterName
_[Optional]_

The GET parameter that will be used to perform the search query on. By default `q`.

### searchResultsParameterName
_[Optional]_

By default `searchResultsParameterName` is set to "searchResults", meaning that in the template the variable `$searchResults` contains the search results.


## Example sitemap item
|Title       |URL          |Regex|Component    |Template   |Parameters                                     |
|------------|-------------|-----|-------------|-----------|-----------------------------------------------|
|Search page |/search      |false|SearchComponent|base     |searchParameterName: "q"                       |
|            |             |     |             |           |searchResultsParameterName: "results"          |

## Parent
[CachableBaseComponent](CachableBaseComponent)