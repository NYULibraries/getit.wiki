GetIt links generated from the "Create a stable link to this page" button are **persistent links to a given [OpenURL](https://en.wikipedia.org/wiki/OpenURL)**. If the metadata that generated that URL no longer has enough or the correct information to pull holdings, etc., from the source(s) then the content of the page will be different than when the generate button was initially clicked.

For instance, this generated stable link, https://getit.library.nyu.edu/go/9450859, includes a "rfr_id" of "dedupmrg492292164". But [searching Primo](http://bobcat.library.nyu.edu) for this ID shows that it no longer exists. If we relied on a dense metadata-heavy OpenURL instead of a Primo ID which is subject to change then the persistent nature of this URL would be more stable. The GetIt "stable links" are not persistent links to a record's holdings. They will reevaluate the metadata saved in the OpenURL in the current context.

## Alternatives

### Primo permalinks

The Primo NUI now offers a "permalink" to a found record. For the above record a Primo "permalink" would look like this:

> http://bobcat.library.nyu.edu/primo-explore/fulldisplay?docid=dedupmrg492292164&context=L&vid=NYU&lang=en_US

### Bobcat-link microservice

We also support the permalink method described by the bobcat-linker wiki (in a FaaS): https://github.com/nyulibraries/bobcat-linker/wiki

> https://library.nyu.edu/persistent/lcn/dedupmrg492292164

**Note:** That none of these will work because Primo doesn't have a persistent ID and the ID in question here has clearly changed or been removed. In this case all attempts to persistently link to a record based on ID will be broken.

## Note on language

There was clearly a lot of back and forth about what to call the GetIt-generated URLs, hence the "Create a stable link to this page" language. This was settled on because these links are decidedly not "persistent" and have never been.
