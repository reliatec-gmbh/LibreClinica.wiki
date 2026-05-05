# Request For Comment (Tables and APIs)

This is proposal document with intent to remove jmesa library used for server side table generation and replace it with something that is more maintainable. Currently jmesa is one of the stopper that prevent the switch to from javaee to jakarta. The replacement will need to likely use new REST endpoints to fetch data or views from server to present to the client. It should be UI only specific API, not intended for third party system integration

## Current REST APIs

* `/pages/auth/api/*` : ApiSecurityFilter - ApiKey
* `/rest2/*` : pform - user session
* `/rest/*` : restfull URLs - user session

## New UI REST APIs 

proposal (e.g. datatables specific APIs or htmx specific APIs).

* endpoint for each view that needs tabular data e.g.

`/api/ui/datatables/managestudy/studies`

* endpoint for htmx

`/api/ui/htmlx/*`

Those would have to be configured similar to `rest` or `rest2` to use user session for authentication. However for API code itself services in `/pages/auth/api` look more modern and that style would be also better to use.