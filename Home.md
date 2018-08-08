# tldr
Welcome to the prudence wiki!
This single page wiki is stream-of-consciousness-style summary of the thinking behind the development of prudence.
Be warned - this might reveal some of how the mind of numical works...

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
*  as prettiness not sought basic css will be about the only non-js assets; hence simple build system will be sufficient; hence no webpack (!); let's try parceljs instead
* a note of the last decision: have been dying to try it out parceljs - this is a perfect use case ;-)
* iterative model of development, and lack of standards to adhere to, mean the code evolution likely to be rapid; hence code quality measures to focus on acceptance testing rather than unit testing - the latter only where a TDD approach supports component development

# Let's go...


