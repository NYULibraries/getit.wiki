Services are what GetIt is all about. Services help patron's get the identified resource.
We have services for getting full text and physical copies, getting cover images, enhancing metadata, getting tables of contents,
linking to other articles that have cited the work, linking to document delivery options and a slew of others covered below.
Learn more about services on the [Umlaut page](/team-umlaut/umlaut/wiki/What-is-Umlaut-anyway%3F#aggregator).

## Which services will show up?
We display services on the principle that we want to give the user all of their options given their context at the time of the request.

All requests get the [default services](Services#default-services).
Which additional services are in play for a given request depends on a combination of IP, user status (if logged in) and URL.

For an example lets take an NYU Health Sciences student.
If the student hasn't logged in, but is at the Health Science Library
(and hence, in the HSL IP range), the services in play are

  - [HSL services](Services#nyu-health-sciences-libraries-only-services) (from IP) and
  - [default services](Services#default-services)

but if the same Health Sciences student is at the Bobst Library (NYU IPs) and logs in, the services in play would be

  - [HSL services](Services#nyu-health-sciences-libraries-only-services) (from user status),
  - [NYU services](Services#nyu-including-nyu-abu-dhabi-only-services) (from the IP) and
  - [default services](Services#default-services)

Finally, if the student was off campus, not logged in, and routed to GetIt from the HSL BobCat skin (with an HSL URL),
the services in play would be

  - [HSL services](Services#nyu-health-sciences-libraries-only-services) (from URL) and
  - [default services](Services#default-services)


## Enabled Services
Below is a complete list of currently enabled services for all institutions.

### Default Services
By [default](/NYULibraries/getit/blob/master/config/umlaut_services.yml#L15) we've enabled several services to display before the page renders:

  - [Primo](/team-umlaut/umlaut-primo/blob/master/lib/umlaut_primo/primo_service.rb):
    includes full text links, table of contents and enhanced metadata for the resource
  - [Amazon 1](/team-umlaut/umlaut/blob/master/app/service_adaptors/amazon.rb):
    includes enhanced metadata and cover images
  - [NYU's Wayfinder](/NYULibraries/getit/blob/master/lib/service_adaptors/wayfinder.rb):
    provides a link back to the source of the OpenURL for select sources

and several services to display [after the page renders](/NYULibraries/getit/blob/master/config/umlaut_services.yml#L84):

  - [Primo/Aleph](/team-umlaut/umlaut-primo/blob/master/lib/umlaut_primo/primo_source.rb):
    includes holdings with Aleph availability info
  - [Amazon 2](/team-umlaut/umlaut/blob/master/app/service_adaptors/amazon.rb):
    includes abstracts, highlighted links, search inside and excerpts
  - [CoverThing](/team-umlaut/umlaut/blob/master/app/service_adaptors/cover_thing.rb): includes cover images
  - [Elsevier Covers](/team-umlaut/umlaut/blob/master/app/service_adaptors/elsevier_cover.rb): includes cover images
  - [Ulrichs Covers](/team-umlaut/umlaut/blob/master/app/service_adaptors/ulrichs_cover.rb):
    includes cover images
  - [Google Book Search](/team-umlaut/umlaut/blob/master/app/service_adaptors/google_book_search.rb):
    includes full text links, cover images, highlighted links, search inside and excerpts
  - [Web of Knowledge Citations](/team-umlaut/umlaut/blob/master/app/service_adaptors/isi.rb):
    includes citations from Web fo Knowledge
  - ~~[Journal Citation Reports](/team-umlaut/umlaut/blob/master/app/service_adaptors/jcr.rb):
    includes highlighted link to impact report for journal title~~ Disabled because NYU no longer subscribes (11/2015)
  - [Email Exporting](/team-umlaut/umlaut/blob/master/app/service_adaptors/email_export.rb):
    includes a link to send the citation to email
  - [Txt Holding Exporting](/team-umlaut/umlaut/blob/master/app/service_adaptors/txt_holding_export.rb):
    includes a link to send the selected holding to a mobile phone
  - [HathiTrust](/team-umlaut/umlaut/blob/master/app/service_adaptors/hathi_trust.rb):
    includes full text links, highlighted links, search inside and excerpts
  - [ISBN Database](/team-umlaut/umlaut/blob/master/app/service_adaptors/isbn_db.rb):
    include a link to price information on [ISBNdb.com](http://isbndb.com/)
  - [Internet Archive](/team-umlaut/umlaut/blob/master/app/service_adaptors/internet_archive.rb):
    includes full text links, audio links and highlighted links based on a title/author search in [the Internet Archive](http://archive.org/)
  - [WorldCat](/team-umlaut/umlaut/blob/master/app/service_adaptors/worldcat.rb):
    includes highlighted link to resource in WorldCat
  - [WorldCat Identities](/team-umlaut/umlaut/blob/master/app/service_adaptors/worldcat_identities.rb):
    includes highlighted links to WorldCat identities

### NYU (including NYU Abu Dhabi) Only Services
We have configured some [services only for NYU](/NYULibraries/getit/blob/master/config/umlaut_services.yml#L267).
The services that run before the page loads are:

  - [NYU's SFX](/team-umlaut/umlaut/blob/master/app/service_adaptors/sfx.rb):
    the first service to run and includes full text links, highlighted links for DOI,
    abstracts and tables of contents
  - [NYU's RefWorks Export](/NYULibraries/getit/blob/master/lib/service_adaptors/open_url_service.rb):
    includes link to send the citation to RefWorks via the
    [NYU Libraries' citations exporting webservice](https://github.com/NYULibraries/ex_cite)
  - [NYU's EndNoteWeb Export](/NYULibraries/getit/blob/master/lib/service_adaptors/open_url_service.rb):
    includes link to send the citation to EndNoteWeb via the
    [NYU Libraries' citations exporting webservice](https://github.com/NYULibraries/ex_cite)
  - [NYU's EasyBib Export](/NYULibraries/getit/blob/master/lib/service_adaptors/open_url_service.rb):
    includes link to send the citation to EasyBib via the
    [NYU Libraries' citations exporting webservice](https://github.com/NYULibraries/ex_cite)
  - [NYU's RIS Download](/NYULibraries/getit/blob/master/lib/service_adaptors/open_url_service.rb):
    includes link to download the citation as RIS via the
    [NYU Libraries' citations exporting webservice](https://github.com/NYULibraries/ex_cite)
  - [NYU's BibTex Download](/NYULibraries/getit/blob/master/lib/service_adaptors/open_url_service.rb):
    includes link to download the citation as BibTex via the
    [NYU Libraries' citations exporting webservice](https://github.com/NYULibraries/ex_cite)

The services that display after the page loads are:

  - [NYU's ILLiad Export](/NYULibraries/getit/blob/master/lib/service_adaptors/open_url_service.rb):
    includes link to request this item via ILL, doesn't displays if there are holdings or full text links
  - [Ulrichs Link](/team-umlaut/umlaut/blob/master/app/service_adaptors/ulrichs_link.rb):
    includes a highlighted_link to the Ulrich's periodical directory
  - [Scopus Citations](/team-umlaut/umlaut/blob/master/app/service_adaptors/scopus.rb):
    includes citation links, "similar articles" links, "more by these authors" links and abstracts from scopus.
  - [E-ZBorrow](/team-umlaut/umlaut_borrow_direct): determines E-ZBorrow availability and presents in-page option to request.

### Cooper Union Only Services
We have configured some [services only for CU](/NYULibraries/getit/blob/master/config/umlaut_services.yml#L396).
The services that are run before the page loads are:

  - [Cooper Union's SFX](/team-umlaut/umlaut/blob/master/app/service_adaptors/sfx.rb)
    the first service to run and includes full text links, highlighted links for DOI,
    abstracts and tables of contents

The services that display after the page loads are:

  - [Scopus Citations](/team-umlaut/umlaut/blob/master/app/service_adaptors/scopus.rb):
    includes citation links, "similar articles" links, "more by these authors" links and abstracts from scopus.

### New School Only Services
We have configured some [services only for NS](/NYULibraries/getit/blob/master/config/umlaut_services.yml#L442).
The services that are run before the page loads are:

  - [New School's SFX](/team-umlaut/umlaut/blob/master/app/service_adaptors/sfx.rb)
    the first service to run and includes full text links, highlighted links for DOI,
    abstracts and tables of contents
  - [GetIt @ NYU](/NYULibraries/getit/blob/master/lib/service_adaptors/open_url_service.rb):
    includes link to NYU's GetIt services

The services that display after the page loads are:

  - [Ulrichs Link](/team-umlaut/umlaut/blob/master/app/service_adaptors/ulrichs_link.rb):
    includes a highlighted_link to the Ulrich's periodical directory
  - [New School's bX](/team-umlaut/umlaut/blob/master/app/service_adaptors/bx.rb):
    includes links to "similar" articles as determined by bX.
  - [E-ZBorrow](/team-umlaut/umlaut_borrow_direct): determines E-ZBorrow availability and presents in-page option to request.

### NYU Health Sciences Libraries Only Services
We have configured some [services only for HSL](/NYULibraries/getit/blob/master/config/umlaut_services.yml#L508).
The services that are run before the page loads are:

  - [NYU Health Sciences Libraries's SFX](/team-umlaut/umlaut/blob/master/app/service_adaptors/sfx.rb)
    the first service to run and includes full text links, highlighted links for DOI,
    abstracts and tables of contents

## Service Types
Service types are broad categories of services, including fulltext, local holdings, document delivery and help.
GetIt organizes service links and information in logical groups based on the service types.
Umlaut comes with a number of [service types](/team-umlaut/umlaut/blob/master/db/orig_fixed_data/service_type_values.yml).
At NYU, we added an [additional one](/NYULibraries/getit/blob/master/config/umlaut_service_type_values.yml).

### Order of Service Types
In Umlaut, service types are displayed in
[sections](https://github.com/team-umlaut/umlaut/wiki/Customizing#section-configuration).
The order we have defined for our service type sections in GetIt is:

- main section
  - search inside
  - fulltext
  - holding
  - document delivery (ILL)
  - audio
  - excerpts
  - table of contents
  - abstract

- sidebar
  - wayfinder (Back to BobCat)
  - help
  - [coins](http://ocoins.info/)
  - export citation
  - highlighted link
  - related items


## Service Logic
Below is pseudo code for seeing what the service specified does. It is not comprehensive but is included to provide an overview
of what the specified service does (and doesn't do). For the full logic, please look at the actual code.

### [SFX](/team-umlaut/umlaut/blob/master/app/service_adaptors/sfx.rb)
    Set SFX URL = OpenURL
    Add URL params for SFX:
      SFX URL += sfx.response_type=multi_obj_xml # API param
      if no date and no year and no (pmid or doi):
        SFX URL += sfx.ignore_date_threshold=1
        SFX URL += sfx.show_availability=1
      if doi:
        SFX URL += sfx.doi_url=http://dx.doi.org
    Call SFX API based on SFX URL
    Parse response:
      # These are the basics
      Grab SFX Context Objects
      Loop through SFX Context Objects:
        Grab SFX Targets for SFX Context Object
        Loop through SFX Targets:
          Determine Umlaut category (fulltext, document_delivery, etc) based on SFX Target service type mappings.  If we're not interested in that service type, go to the next SFX Target
          Add Umlaut service:
            Display text from SFX Target public name
            URL from SFX Target URL
            Coverage information from threshold coverage statement and embargo statement
            Source from SFX Target displayer
      Add related objects as See Also links
      For journals only, enhance Umlaut OpenURL based on SFX Context Object Attributes.  Enhancements are available to subsequent services.

### [Primo](/team-umlaut/umlaut-primo/blob/master/lib/umlaut_primo/primo_service.rb)
    Search Primo web service based on:
      Primo ID
      issn or isbn
      title, author AND genre (genre search is an "ANY" search with exact precision)
    Parse web service response:
      Enhance Umlaut OpenURL from PNX addata section.  Enhancements are available to subsequent services:
        :jtitle => { :overwrite => false },
        :btitle => { :overwrite => true }, :aulast => { :overwrite => true },
        :aufirst => { :overwrite => true }, :aucorp => { :overwrite => true },
        :au => { :overwrite => true }, :pub => { :overwrite => true },
        :place => { :value => :cop, :overwrite => false },
        # Prefer SFX journal titles to Primo journal titles
        :title => { :value => :jtitle, :overwrite => false},
        :title => { :value => :btitle, :overwrite => true},
        # Primo lccn and oclcid are spotty in Primo, so don't overwrite
        :lccn => { :overwrite => false }, :oclcnum => { :value => :oclcid, :overwrite => false}
      Get holdings and store for later processing via Aleph:
        Skip web resources
      Get electronic resources:
        Skip if no URL
        Skip if there is a duplicate URL already seen from Primo
        Skip if genre not book, there are other fulltext links in Umlaut and SFX controls URL:
          SFX controls the URL if the hostname is in a nightly load from SFX
      Get TOCs

### [Primo Source](/team-umlaut/umlaut-primo/blob/master/lib/umlaut_primo/primo_source.rb) (Aleph) - happens after page has rendered
    For Primo Sources from NYU01 (handles dedupmgr from Primo):
      If journal:
        Get coverage from Aleph bib (via call to Aleph API)
        Get coverage from Aleph holdings (via call to Aleph API)
      If not journal:
        Expand Aleph items (via call to Aleph API):
          If items less than 10:
            Parse Aleph items for statuses, requestability, etc.
            One Primo Source becomeS many, since Aleph->Primo is stupid
      Dedup to handle Aleph->Primo's stupidity
