More coming on GetIt's implementation of BorrowDirect adapter as an E-ZBorrow adapter.

https://github.com/team-umlaut/umlaut_borrow_direct
https://github.com/jrochkind/borrow_direct
https://relais.atlassian.net/wiki/display/ILL/Relais+web+services

## `authentication.sh`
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

## `find_item.sh`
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
