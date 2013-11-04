Holding requests in GetIt allow users to page, scan, recall, ILL and generally
request Aleph holdings. The holding request mechanism attempts to recreate Aleph
logic based on an Aleph holding (item is probably more correct) and the current
user to determine whether or not to display a request link and which request
options to show.

## Holdings
In GetIt, holdings are stored as an Umlaut
[`ServiceResponse`](/team-umlaut/umlaut/wiki/Writing-a-service-plugin#adding-serviceresponses)
with the Aleph information for the item. In order to easily access the 
holding nature of the this particular service response, we 
[decorate](http://en.wikipedia.org/wiki/Decorator_pattern) the `ServiceResponse` via a
[`Holding`](/NYULibraries/getit/blob/master/app/models/holding.rb) model.
The `Holding` model helps us wrangle the Aleph information and tells us
things like if this holding is available, recallable, in processing, offsite, on order,
available for ILL, checked out, "on shelf", requested and/or _request-able_. 
These determinations are based on what we've gleaned about Aleph logic (scary, I know) and 
based on the [latest](Scheduled-Jobs#aleph-refresh) Aleph tables for the given environment.

## Holding Request Authorizer
With the `Holding` model telling us much of what we want to know regarding _request-ability_ of
the Aleph item, some users have more request ability than others, e.g. PhD students can page books
that are "on shelf" whereas undergrads cannot. That's where the 
[`HoldingRequestAuthorizer`](/NYULibraries/getit/blob/master/app/helpers/holding_request_authorizer.rb)
comes in. The `HoldingRequestAuthorizer` takes a holding and the current user and 
determines whether the user can place a request of and kind (including ILL) on the holding.

This is determined by a series of checks:

1.  If the holding is eligible for ILL requesting, display the button and offer an
    ILL option in the request [modal window](http://en.wikipedia.org/wiki/Modal_window).
2.  If the holding is always _request-able_ and there is no logged in user,
    display the button, but send the user to log in before displaying the request
    modal window. This can result in the rare case that a user sees a request
    button before they log in, but no request button after they log in.
3.  If the holding is "on shelf" and _request-able_, and
    [the user has hold permission and hold "on shelf" permission](User-Aleph-Permissions),
    display the button and offer page and
    scan options in the modal window.
4.  If the holding is recallable and _request-able_, and
    [the user has hold permissions](User-Aleph-Permissions),
    display the button and offer a recall option in the modal window.
5.  If the holding is in processing and _request-able_, and 
    [the user has hold permissions](User-Aleph-Permissions),
    display the button and offer a in processing option in the modal window.
6.  If the holding is offsite and _request-able_, and 
    [the user has hold permissions](User-Aleph-Permissions),
    display the button and offer offsite request and scan option in the modal window.
7.  If the holding is on order and _request-able_, and
    [the user has hold permissions](User-Aleph-Permissions),
    display the button and offer a on order option in the modal window.
