# CardManager eBay sign-in return page

eBay requires an https page to send its sign-in result to. This page just forwards it
(`?code=...&state=...`) to the CardManager app (`cardmanager://ebay-auth`). It stores nothing.
