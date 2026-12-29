# TV remote

A remote for a Samsung TV, in a phone's browser on the same Wi-Fi: http://remote.nathanham.tech
(nathanham.tech/remote sends you here). It finds the TV the first time,
then opens straight to it, and finds it again if the router gives it a new address (it knows the
TV by its ID). Tap the TV's name to switch TVs. You can also enter an address under More, or add it
to the link after a `#`.

**This site must not have https.** The TV only offers an unsecured connection, which browsers
refuse from https pages, and Safari switches to https wherever it works. The domain's CAA record
(`remote`, `0 issue ";"`) stops GitHub from getting a certificate, so leave it in place.
