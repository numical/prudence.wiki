# tldr
Welcome to the prudence wiki!
This single page wiki is a stream-of-consciousness-style summary of the thinking behind the development of prudence.
Be warned - this might reveal some of how my mind works...

# Initial design assumptions
* the brief is (probably intentionally) broad, hence many functional options
* however in absence of real product owner let's assume the target user is a dev, so:
* UI focus on power rather than prettiness
* target host is a dev machine - powerful with latest, greatest installed
* responsive (as some devs insist on the wrong screen orientation) but not mobile-first
* no need for server component: client-side app only
* a note on this last assumption: given the most likely powerful host there would be no need for any app-specific server functionality such as caching (can rely on http caching), pagination (ditto), etc.  The most likely need might be a proxy for security but this is not app-specific so would be set up at the network level.  

# Initial technical decisions
* a powerful UI  is best evolved with user feedback; hence low coupling/high cohesion essential for incremental application development; hence use a component model - React
* moreover the data flows (essentially long, deep arrays) suit  functional approach to UI rendering - again a React strength
* to ```create-react-app``` or not to ```create-react-app```?  On balance not - as all the bells and whistles it brings are targeted at comsumer apps and are overkill here; moreover I should write some code too...
* data handling? flux? redux?  Probably all overkill as no CRUD needed - rely on top component pushing properties down - this might be require revisiting as the search query UI becomes more complicated 
*  as prettiness not sought basic css will be about the only non-js assets; hence simple build system will be sufficient; hence no webpack (!); let's try parceljs instead
* a note of the last decision: have been dying to try it out parceljs - this is a perfect use case :-)
* iterative model of development, and lack of standards to adhere to, mean the code evolution likely to be rapid; hence code quality measures to focus on acceptance testing rather than unit testing - the latter only where a TDD approach supports component development

# Let's go... the development skeleton
* ```npm i react react-dom babel-preset-react babel-preset-env parcel-bundler```
* note: [this](http://blog.jakoblind.no/react-parcel) is a nice intro to setting up a parceljs-based project;
* ```.bablerc``` and ```.browserslistrc``` set up to target only modern browsers so hopefully minimal transpilation
* more ```.gitignore``` faff for parcel and IDE artifacts
* now create skeleton components - ```App, Criteria, Results``` and run up in dev mode
* looks good! (well, actually - awful) - take a look: checkout git tag [01-dev-skeleton](https://github.com/numical/prudence/tree/01-dev-skeleton) and run ```npm start```

# Building and testing walking skeleton
* add a build script to package.json - using rimraf to ensure complete rebuild
* add selenium-based acceptance tests
* note: selenium requires binary drivers for each browser you wish to test on
* the easiest way is to add a symlink to the bundled driver file (MacOS only)  using the shell script ```createSymLinkOnpath.sh``` in the ```bin``` directory
* if you do not wish to do this, the just skip running the acceptance tests
* one gotcha is running the tests against a build off a local web server - the package npm-run-all helps hugely here 
* also using mocha, chai, http-server
* take a look: checkout tag [02-walking-skeleton](https://github.com/numical/prudence/tree/02-walking-skeleton) and run ```npm test```

# Start structuring the app
* start adding mock functionality to suss out the structure of the app and the data flows
* a gotcha with es6/7 stuff - object rest spreading, async/await etc. - had to fiddle with babel
* so have decided on the (pretty obvious) duo of a ```Criteria``` component that builds up a query string and a ```Results``` component that deals with a returned array
* the actual HTTP call is hived off into a wrapper module
* ultimately an alternative ```Error``` component will be required 
* take a look: checkout tag [03-data-flow](https://github.com/numical/prudence/tree/03-data-flow)

# Add an error flow
* add criteria elements - currently just text boxes for URL and queryString
* note that we are going down the developer-friendly (and development-friendly) explicit String approach rather than a graphical form
* think now how errors will be handled
* also enable a repeatable, deterministic test mode
* take a look: checkout tag [04-error-flow](https://github.com/numical/prudence/tree/04-error-flow)

# Add HTTP calls
* using fetch without polyfill
* kept test mode as well
* take a look: checkout tag [05-add-fetch](https://github.com/numical/prudence/tree/05-add-fetch)

# Display raw results 
* add another component to display the stringified results
* take a look: checkout tag [06-raw-results](https://github.com/numical/prudence/tree/06-raw-results)

# Fix acceptance tests
* Eek!  No continuous integration process so I have allowed acceptance tests to lapse.  They now fail.
* Fix this:
* take a look: checkout tag [07-correct-acceptance-tests](https://github.com/numical/prudence/tree/07-correct-acceptance-tests) 

# Immediate Plans
1. make results in 'raw' mode more readable - a tree? say [react-json-view](https://github.com/mac-s-g/react-json-view)
1. add display mode to Results - 'raw' and, say, 'tree'
1. illustrate development of 'pretty' display mode -  a true component heirarchy based on a tree walk

# Future Plans
* back to Criteria: decide whether form or intelligent-text (auto-complete etc) approach is more developer-friendly
* in real world probably the latter but likely just to use an existing library
* hence might go down form approach to better demo intra-component data flows.
* search history accessible via dropdown
* eventually, styling




