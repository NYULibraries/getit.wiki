# Contributing to GetIt
So you want to contribute code to GetIt? Awesome!
We encourage the following for getting enhancements/fixed incorporated into GetIt.

1. Browse the source
2. Report bugs on GitHub Issues
3. Fork the repo and submit a pull request on GitHub, bonus points for increasing the testing coverage

## Testing 
[We](https://coveralls.io/r/NYULibraries/getit?branch=master)
[love](https://coveralls.io/r/NYULibraries/exlibris-nyu?branch=master)
[tests](https://coveralls.io/r/scotdalton/exlibris-aleph).
[Seriously](https://coveralls.io/r/scotdalton/exlibris-primo).
Please make sure you have tests to accompany your code changes.
A pull request with just a failing test is lovely.  
A pull request with just code changes and no tests is whatever the opposite of lovely is.
Tests are in [`test`](/NYULibraries/getit/blob/master/test).
For testing framework, we use the [default Rails mechanisms](http://guides.rubyonrails.org/testing.html).
For deterministic HTTP testing we use [VCR](/vcr/vcr).

## Environments
Check out the various [environments](wiki/Environments) available.

## Jenkins
We use Jenkins and capistrano to deploy our code, so once your pull request has been merged, the changes will be
pushed automatically to the appropriate environment.

## Components
There are many different parts to GetIt, which means plenty of opportunities to contribute to improving the application.
The main components are detailed below.

### UI
This being a rails application, UI components are in [`app/views`](/NYULibraries/getit/blob/master/app/views) 
and [`app/assets`](/NYULibraries/getit/blob/master/app/assets).  At the NYU Division of Libraries we have a 
[shared set of layouts and assets](/NYULibraries/nyulibraries_assets) that we leverage across applications so 
you may want to start there.

Keep in mind we use [Twitter's Bootstrap](http://twitter.github.io/bootstrap/) front-end framework to, well, bootstrap
our UI.

### Resolutions Services
The first stop in local service development is [Umlaut's wiki](/team-umlaut/umlaut/wiki/Writing-a-service-plugin).
Then, if your service is Primo related, checkout [Umlaut Primo](/team-umlaut/umlaut-primo).
Then, you should probably checkout what [we currently have](wiki/Services).

If you still want to write a local service adaptor, we put ours services in 
[`lib/service_adaptors`](/NYULibraries/getit/blob/master/lib/service_adaptors).

### Holding Requests
We have a custom [controller](/NYULibraries/getit/blob/master/app/controllers/holding_requests_controller.rb) 
and [helper](/NYULibraries/getit/blob/master/app/helpers/holding_requests_helper.rb) that handles our 
Aleph holding request functionality. 
It's [horribly complicated](https://codeclimate.com/github/NYULibraries/getit/HoldingRequestsHelper)
and could really use some simplification, hint, hint.

### Searching
We use [Umlaut's Sfx4Solr](/team-umlaut/umlaut/tree/master/app/controllers/search_methods/sfx4_solr#sfx4solr) 
functionality for searching.

### ExLibris Configuration
For all ExLibris related configuration we leverage a shared [Exlibris NYU gem](/NYULibraries/exlibris-nyu). 

### Login
We use a custom extension of [Authlogic](/binarylogic/authlogic) for [PDS](/scotdalton/authpds) at [NYU](/scotdalton/authpds-nyu).
