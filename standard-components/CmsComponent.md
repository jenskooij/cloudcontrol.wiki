# CmsComponent

## Overview
The CmsComponent is used for the routing and handling for the CMS.

|Sitemap Compatible|Application Compatible|Parameters                              |
|------------------|----------------------|----------------------------------------|
|true              |true                  |`cmsPrefix, whitelistIps, blacklistIps` |

## Parameters
### cmsPrefix
**Required**

The parameter `cmsPrefix` sets the uri prefix which the cms uses for operation.
By default this parameter is set to `cms`, because the default configuration uses the `/cms` uri as location for the cms.

### whitelistIps
_[Optional]_

A comma separated list of IP adresses that are whitelisted to use the cms. If this parameter is ommited, **all** IPs are by default whitelisted.

### blacklistIps
_[Optional]_

A comma separated list of IP adresses that are blacklisted and therefor excluded to use the cms. If this parameter is ommited, **no** IPs are by default blacklisted.

## Example sitemap item
|Title|URL          |Regex|Component    |Template   |Parameters                                |
|-----|-------------|-----|-------------|-----------|------------------------------------------|
|Title|/^\/cms(.*)/ |true |CmsComponent |cms        |cmsPrefix: "cms"                          |
|     |             |     |             |           |whitelistIps: "127.0.0.1, ::1, localhost" |
|     |             |     |             |           |blacklistIps: "malicioushost.net"         |

## Parent
[BaseComponent](BaseComponent)