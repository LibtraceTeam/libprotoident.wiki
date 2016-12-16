## Libprotoident

Libprotoident is a library that attempts to identify the application protocol being used by traffic flows, requiring no more than four bytes of application payload per packet. The aim is to support traffic classification in cases where full deep-packet inspection is not possible, e.g. packet traces captured from networks where most of the payload had to be removed for privacy reasons.

Many of the trace sets on [WITS](http://wand.net.nz/wits), for instance, are truncated to contain four bytes of application payload and therefore libprotoident can be used to classify traffic in these traces.

**Download the latest release of libprotoident [here](http://research.wand.net.nz/software/libprotoident.php)**

## Libprotoident Documentation
* [[ChangeLog | ChangeLog]]
* [[List of Supported Application Protocols | SupportedProtocols]]
* [[List of Supported Application Categories | SupportedCategories]]

