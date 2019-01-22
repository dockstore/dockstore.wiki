This is a general guide for Dockstore Developers to follow to ensure consistent style across the webservice, UI, and CLI. It is a living document, and will be continue being updated as time goes on.

# General

## Descriptor Types
'cwl', 'wdl', and 'nfl' should be avoided as a language type as none them are mentioned in the respective official sites.  'CWL', 'WDL, and 'NFL' are the short names of the descriptor types.  'Common Workflow Language', 'Workflow Description Language', and 'Nextflow' are the long version of the descriptor types.


# UI Conventions
A collection of conventions and guides for the [Dockstore UI](https://github.com/dockstore/dockstore-ui2).
## Material
* the theme we use is described in the file [material.scss](https://github.com/dockstore/dockstore-ui2/blob/develop/src/material.scss)
* buttons in a button group should have mr-2 applied to all elements except the rightmost
* buttons should have a short and descriptive tooltip that does not appear right away
* raised/flat buttons should only be used for major page actions
* only one FAB on a page at a time
* in cards and modals, footer buttons should be text buttons unless performing a major action (ex. save new version)
* all top level containers/divs should have at least m-1 so that they look good on mobile
* all buttons should have unique IDs so that they can be used for testing purposes
* use routerLink for internal links, href for external

## Angular
* follow the [Official Angular Style Guide](https://angular.io/guide/styleguide)
* adhere to [TSLint](https://github.com/dockstore/dockstore-ui2/blob/develop/tslint.json)
* observables should be unsubscribed when no longer user: see [stack overflow](https://stackoverflow.com/questions/38008334/angular-rxjs-when-should-i-unsubscribe-from-subscription/41177163#41177163)
* use [JSDoc](http://usejsdoc.org/about-getting-started.html) for documentation
* avoid using type any, use specific types or create your own
* use GA4GH V2 Endpoints when possible

## PR Checklist
Display-related checks:

- Every HTTP call triggers loading
- Every button has tooltips
- Every HTTP error handles error 
- Dialog errors do not close dialog
- Form state is cleared upon first loaded or revisited as necessary

Code-related checks:
- Has comments for new large methods
- Has parameter and return types (return void can be omitted, any is permitted for undefined large object types)
- No subscribe without unsubscribe (unless it's an HTTP call which auto unsubscribes)
- No functions in templates (or else it gets called a bajillion times)
- Limited duplicate code
- Karma test for pure functions
- Integration test for UI test

## Notifications (User Feedback)
Assume the user has an extremely slow connection.  Each HTTP request that is in response to a user action will take a lengthy time.  During this time, it may be a good idea to indicate to the user that sometime is happening.  Use may use the global alert service to do this.
- Before the request, use the alert service's start() function
- Successful response should use the alert service's simpleSuccess() or detailedSuccess() function
- Error response should use the alert service's simpleError() or detailedError() function
One action, one alert sequence.

# Webservice Conventions
A collection of conventions and guides for the [Dockstore webservice](https://github.com/ga4gh/dockstore).

* return 404 errors for private entries that a user does not have access to instead of a 401 (similar to what GitHub does)
* [Checkstyle](https://github.com/ga4gh/dockstore/blob/develop/checkstyle.xml) is used for checking Java style
* [Codestyle](https://github.com/ga4gh/dockstore/blob/develop/codestyle.xml) is used by IntelliJ
# CLI Coventions
A collection of conventions and guides for the [Dockstore CLI](https://github.com/ga4gh/dockstore).
