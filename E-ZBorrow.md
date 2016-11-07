The E-ZBorrow (EZB) service looks up an item in EZB given an ISBN and presents an option to submit a request in GetIt. If the exact item cannot be found the option to search in the native interface is always presented.

This service is an implementation of the [UmlautBorrowDirect plugin](https://github.com/team-umlaut/umlaut_borrow_direct) which was created as an Umlaut wrapper for the [BorrowDirect api wrapper gem](https://github.com/jrochkind/borrow_direct). BorrowDirect and EZB are essentially the same product with the same API, the key difference being the specific keys and endpoints, which we've implemented as environment variables we change at runtime per institution.

## Authorization

The option to search and request via EZB will only display if [the following authorization conditionals are met](https://github.com/NYULibraries/getit/blob/development/app/controllers/umlaut_controller.rb#L35):

- The user is logged in AND
- The logged in user is [a valid EZBorrow user](/NYULibraries/getit/blob/development/app/policies/ezborrow_authorizer.rb#L17-L23) AND
- There are not any holdings that match an [available status](/NYULibraries/getit/blob/development/app/controllers/umlaut_controller.rb#L167) at the current institution library for [the set of sublibraries in the config](/NYULibraries/getit/blob/master/config/umlaut_services.yml#L308)

## Query E-ZBorrow API directly in bash

### `authentication.sh`
```
#! /bin/bash

EZB_API_KEY="ezborrow-api-key"
EZB_PID="ezborrow-partnership-id"
EZB_LIBRARY_SYMBOL="ezborrow-library-symbol"
EZB_PATRON_BARCODE="ezborrow-patron-barcode"
EZB_HOST="https://your-ezborrow-host.com"

curl -X POST "$EZB_HOST/portal-service/user/authentication" \
  -H 'Content-Type: application/json' \
  -d "{
        \"ApiKey\": \"$EZB_API_KEY\",
        \"UserGroup\": \"PATRON\",
        \"PartnershipId\": \"$EZB_PID\",
        \"LibrarySymbol\": \"$EZB_LIBRARY_SYMBOL\",
        \"PatronId\": \"$EZB_PATRON_BARCODE\"
      }"

```

### `find_item.sh`
```
#! /bin/bash

EZB_HOST="https://your-ezborrow-host.com"
EZB_AID="ezborrow-authentication-id-returned-from-auth-call"
EZB_PID="ezborrow-partnership-id"

ISBN="isbn-were-searching-for"

curl -X POST "$EZB_HOST/dws/item/available?aid=$EZB_AID" \
  -H 'Content-Type: application/json' \
  -d "{
      \"PartnershipId\":\"$EZB_PID\",
      \"ExactSearch\":[
        {
        \"Type\": \"ISBN\",
        \"Value\": \"$ISBN\"
        }
      ]
      }"

```

## API Documentation

- [https://relais.atlassian.net/wiki/display/ILL/Relais+web+services](https://relais.atlassian.net/wiki/display/ILL/Relais+web+services)
