# TV remote

A remote for a Samsung TV, in a phone's browser on the same Wi-Fi: http://remote.nathanham.tech
(nathanham.tech/remote sends you here). Enter the TV's address under More the first time, or
add it to the address after a `#`.

**This site must not have https.** The TV only offers an unsecured connection, which browsers
refuse from https pages, and Safari switches to https wherever it works. The domain's CAA record
(`remote`, `0 issue ";"`) stops GitHub from getting a certificate, so leave it in place.
