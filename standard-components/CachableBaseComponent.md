# CachableBaseComponent

## Overview

Doesn't have any funtionality of it's own, much like [BaseComponent](/jenskooij/cloudcontrol/wiki/BaseComponent), it does however take care of page caching.

|Sitemap Compatible|Application Compatible|Parameters        |
|------------------|----------------------|------------------|
|true              |true, but not advised |`cachable, maxage`|

## Parameters
### cachable
_[Optional]_

Can be `true` or `false`. Is set to `true` by default. This is build to be able to disable the caching machanism for derived classes ([SearchComponent](/jenskooij/cloudcontrol/wiki/SearchComponent), [MultiComponent](/jenskooij/cloudcontrol/wiki/MultiComponent), [DocumentFolderComponent](/jenskooij/cloudcontrol/wiki/DocumentFolderComponent), [DocumentComponent](/jenskooij/cloudcontrol/wiki/DocumentComponent), [NotFoundComponent](/jenskooij/cloudcontrol/wiki/NotFoundComponent))

### maxage
_[Optional]_

The amount of time this page can be cached, defaults to `P7D`, which is seven days. The timeformat is described [here](http://php.net/manual/en/dateinterval.construct.php), and is based on [ISO 8601 duration specification](http://en.wikipedia.org/wiki/Iso8601#Durations)

## Example sitemap item
|Title|URL     |Regex|Component            |Template   |Parameters       |
|-----|--------|-----|---------------------|-----------|-----------------|
|Title|/my-page|false|CachableBaseComponent|my-template|`cachable`: true |
|     |        |     |                     |           |`maxage`: P14D   |

## Parent
[BaseComponent](BaseComponent)