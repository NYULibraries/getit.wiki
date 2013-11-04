It's not you. [[Services]] are **awesome** but _confusing_.
To help get a handle on what services do and where they occasionally go wrong here are some common
questions with their answers.

## I got an electronic version from the Internet Archive, but it's the wrong book. WTF?
Results from the Internet Archive come from a title/author search.
If the title and author are quite general (e.g. "Faith" and "Jacobs"), we get a false positive.
Given this search mechanism, the only way to eliminate these false positives is to turn off the
IA service completely, i.e. for every request. Currently we tolerate these false positives, 
because the benefit of getting good results from IA outweighs the negatives of the false positives.
[Relevance trade-offs](http://en.wikipedia.org/wiki/Precision_and_recall), anyone?

## GetIt is displaying the wrong cover image. Is it even looking?
Unfortunately GetIt can't see... [yet](http://en.wikipedia.org/wiki/Technological_singularity).
What's happening here is that many of GetIt's services use external (to NYU) systems to return relevant results.
Often this is via some sort of standard number (e.g. ISBN, ISSN, OCLC number, LCCN).
Every now and then the external service has miscataloged the resource.
The best course of action is to contact web services and find out where the image is coming from,
and let the vendor know about it.

## I got an electronic version / abstract / preview / search inside for the wrong record. What's the deal?
As mentioned [above](Service-FAQs#getit-is-displaying-the-wrong-cover-image-is-it-even-looking),
GetIt uses external (to NYU) systems to return relevant results. Sometimes they
make mistakes when they catalog the record. To help them correct their mistakes,
let them know about it. If you need help figuring out which bit of metadata they miscataloged, 
contact web services.  We can help.

## Aleph is down.  Will all hell break loose?
Probably not.  The system can generally detect if
[Aleph is down](https://github.com/NYULibraries/exlibris-nyu/blob/master/lib/exlibris/primo/source/nyu_aleph.rb#L270)
and displays the latest information from Primo including location and call number.
GetIt can't get the availability of the item (and, by extension, can't display a request button), 
since availability information is stored in Aleph and, well, Aleph is down.
The "More Info" button _will_ show up and will take users to our general "Aleph is down" page.

Some patrons' login information is also in Aleph, so those patrons won't be able to log in, but we address that at
[the point of login](https://github.com/NYULibraries/pds-custom/blob/master/CHANGELOG.md#2013-10-25).

## A patron has the correct borrower status in Aleph, but isn't given a request button. [What's going on?](http://www.youtube.com/watch?v=jzPA-FrVu3I)
[[Holding requests]] are complicated. There are a few things related to the [user's Aleph permissions](User-Aleph-Permissions)
that could be causing the issue. Please get in touch with web services.  We can help figure it out.
