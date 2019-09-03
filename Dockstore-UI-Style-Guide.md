
# UI Conventions
A collection of conventions and guides for the [Dockstore UI](https://github.com/dockstore/dockstore-ui2).
## Material
* the theme we use is described in the file [material.scss](https://github.com/dockstore/dockstore-ui2/blob/develop/src/material.scss)
* buttons in a button group should have mr-2 applied to all elements except the rightmost
* buttons should have a short and descriptive tooltip that does not appear right away
* raised/flat buttons should only be used for major page actions
* only one FAB (floating action button) on a page at a time
* in cards and modals, footer buttons should be text buttons unless performing a major action (ex. save new version)
* all top level containers/divs should have at least m-1 so that they look good on mobile
* all buttons should have unique IDs so that they can be used for testing purposes
* use routerLink for internal links, href for external
* Dialog and card action buttons aligned right using `fxLayout="row" fxLayoutAlign="end center" fxLayoutGap="10px"`
* Only one PUT/POST/DELETE action can occur at a time, use the alert module.  Disable all similar actions when another action is going on.
* For elements with fixed width that may possibly have really long title and looks weird with word-wrap, use ellipsis + tooltip
* In Dialogs, set focus on the save/edit/update...etc.  Set deletion dialogs, set focus on cancel instead.
* In general, any delete button should have a confirmation dialog accompanied with it.  Unless the button is already in a dialog.
* When moving between pages, clear all alerts
* For dialogs, the sizes to choose from are 300px (small), 500px (medium), 800px (large)
* Do not open a dialog from a dialog. Only one dialog shown at a time. When a dialog is opened, all buttons that open dialogs are disabled.

## Angular
* follow the [Official Angular Style Guide](https://angular.io/guide/styleguide)
* adhere to [TSLint](https://github.com/dockstore/dockstore-ui2/blob/develop/tslint.json)
* observables should be unsubscribed when no longer user: see [stack overflow](https://stackoverflow.com/questions/38008334/angular-rxjs-when-should-i-unsubscribe-from-subscription/41177163#41177163)
* use [JSDoc](http://usejsdoc.org/about-getting-started.html) for documentation
* avoid using type any, use specific types or create your own
* use GA4GH V2 Endpoints when possible
* use prettier for code formatting

## PR Checklist
Display-related checks:

- Every HTTP call triggers loading
- Every button has tooltips
- Every HTTP error handles error 
- Dialog errors do not close dialog
- Form state is cleared upon first loaded or revisited as necessary
- No 0 height elements 

Code-related checks:
- Has comments for new large methods
- Has parameter and return types (return void can be omitted, any is permitted for undefined large object types)
- No subscribe without unsubscribe (unless it's an HTTP call which auto unsubscribes)
- No functions in templates (or else it gets called a bajillion times)
- Limited duplicate code
- Karma test for pure functions
- Integration test for UI test
- No inline styles

## Notifications (User Feedback)
Assume the user has an extremely slow connection.  Each HTTP request that is in response to a user action will take a lengthy time.  During this time, it may be a good idea to indicate to the user that sometime is happening.  Use may use the global alert service to do this.
- Before the request, use the alert service's start() function
- Successful response should use the alert service's simpleSuccess() or detailedSuccess() function
- Error response should use the alert service's simpleError() or detailedError() function
One action, one alert sequence.