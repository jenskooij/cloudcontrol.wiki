# NotFoundComponent

## Overview

Doesn't have any funtionality of it's own, except that it has a hook to set a 404 HTTP header.
Mostly used to be extended by other components, like the [DocumentComponent](DocumentComponent) does.

|Sitemap Compatible|Application Compatible|Parameters|
|------------------|----------------------|----------|
|true              |true                  |none      |

## Parameters
_The NotFoundComponent doesn't have any parameters_

## Example sitemap item
|Title|URL       |Regex|Component        |Template   |Parameters|
|-----|----------|-----|-----------------|-----------|----------|
|Title|/not-found|false|NotFoundComponent|404        |          |

## Parent
[CachableBaseComponent](CachableBaseComponent)

