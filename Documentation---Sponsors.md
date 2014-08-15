# Documentation - Sponsors

## Introduction

A sponsor in BeeHub is an entity that allocates a budget for its users. When a user places a file in BeeHub, the file must be placed in some storage space. The different sponsors provide their storage spaces and so can the users deposit their files in there.

A sponsor can be considered as somebody who pays for booking storage space and who allows his selected users (his sponsored users) to use that storage space.

## Using sponsors

In order to deposit files in BeeHub, a user must be at least sponsored by one sponsor. At this time, whenever you become a BeeHub user you are automatically assigned the sponsor _e-infra_. If you upload a file, then this file will automatically get sponsored by the only sponsor that you will have: _e-infra_.

You can see your sponsors by clicking on the _Sponsors_ option on the main menu bar of the BeeHub web site (which will bring you to https://beehub.nl/system/sponsors/). The tab _My sponsors_ there will let you see which your sponsors are. You can use the other tabs to handle them.

## WebDAV and sponsors
* You can see your **default sponsor** by querying for property `<ns:sponsor xmlns:ns="http://beehub.nl/"/>`. For example, with cURL:

  `curl -n -X PROPFIND --data '<D:propfind xmlns:D="DAV:"><D:prop><ns:sponsor xmlns:ns="http://beehub.nl/"/></D:prop></D:propfind>' -L https://beehub.nl/system/users/john_doe``

* You can **list all** your sponsors by querying for property `<ns:sponsor-membership xmlns:ns="http://beehub.nl/">`. For example, with cURL:

  `curl -n -X PROPFIND --data '<D:propfind xmlns:D="DAV:"><D:prop><ns:sponsor-membership xmlns:ns="http://beehub.nl/"/></D:prop></D:propfind>' -L https://beehub.nl/system/users/john_doe`
