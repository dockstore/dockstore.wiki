
# UI Conventions
A collection of conventions and guides for the [Dockstore UI](https://github.com/dockstore/dockstore-ui2).
## UI Design
* When in doubt, follow the [Google Material Design](https://material.io/design/)
* the theme we use is described in the file [material.scss](https://github.com/dockstore/dockstore-ui2/blob/develop/src/material.scss)
* buttons in a button group should have mr-2 equivalent padding between them
* buttons should have a short and descriptive tooltip that does not appear right away
* raised/flat buttons should only be used for major page actions
* at most only one FAB (floating action button) on a page at a time
* in cards and modals, footer buttons should be text buttons unless performing a major action (ex. save new version)
* all top level containers/divs should have at least m-1 so that they look good on mobile
* use routerLink for internal links, href for external
* Avoid using pixels in your styling. Instead [use rems](https://engageinteractive.co.uk/blog/em-vs-rem-vs-px)
* Dialog and card action buttons aligned right using `fxLayout="row" fxLayoutAlign="end center" fxLayoutGap="1rem"`
* Only one PUT/POST/DELETE action can occur at a time. Use the alert module to handle this.  Disable all similar actions when another action is going on.
* For elements with fixed width that may possibly have a really long title and looks weird with word-wrap, use ellipsis + tooltip (this is mentioned in the Google Material Design link)
* In most dialogs, set focus on the save/edit/update...etc.  For deletion dialogs, set focus on cancel instead.
* In general, any delete button should have a confirmation dialog accompanied with it.  Unless the button is already in a dialog.
* When moving between pages, clear all alerts.
* For dialogs, the sizes to choose from are 30rem (small), 50rem (medium), 80rem (large). Those sizes are specified in the constants.ts file.
* Do not open a dialog from a dialog. Only one dialog shown at a time. When a dialog is opened, all buttons that open dialogs are disabled.
* Every button has a tooltip
* Every HTTP call triggers loading
* Every button has a tooltip
* Every HTTP error handles error 
* Dialog errors do not close dialog
* Form state is cleared upon first loaded or revisited as necessary.  Better yet, lazy load it instead.
* No 0 height elements 
* To determine whether or not a link opens in a new tab, see https://www.w3.org/TR/WCAG20-TECHS/G200.html
  * Exception 1: Footer doesn't need an indicator for links that open in new windows (because it doesn't look nice)
  * Clarification 1: Secured area is anything in the SPA
* When handling a page where the size of user generated content is a variable, use flexbox on the containing div and allow for row wrap when user content cannot fit in allocated space (refer to [this]( https://github.com/dockstore/dockstore-ui2/pull/1458) PR for additional details)
* When adding a banner style (i.e. `mat-card` with one of the `alert-warning`, `alert-info`, and `alert-danger` classes) always pair it with the `mat-elevation-z` class to avoid adding a shadow style to the banner

## Angular
* Use [JSDoc](http://usejsdoc.org/about-getting-started.html) for documentation
* Avoid using type any, use specific types or create your own
* Use GA4GH V2 Endpoints when possible
* Use prettier for code formatting (this should be automatic)
* Don't use two-way binding
* Everything is immutable
* When creating new forms, always make it reactive
* When passing existing values from other components/services/etc, there's mainly two choices: get it from a global store (usually as an observable) or get it from the parent via input(). There are several considerations (and more not mentioned):
  * Does the parent component have the value so that it can pass it down as an input()? If no, immediately disregard input(). We're not going to pass values through multiple children, sibling, or parent.
  * Would you need to subscribe to the value from the store in order to use it (i.e. async pipe not sufficient)? If yes, favor input() a bit more.
  * Would you need to use multiple async pipes and ` | async as unwrappedvalue` does not work? If yes, favor input() a bit more depending on how many pipes
  * a source: https://stackoverflow.com/a/51027980

## PR Checklist

Code-related checks:
- Has comments for new large methods
- Has parameter and return types (return void can be omitted, any is permitted for undefined large object types)
- No subscribe without unsubscribe (unless it's an HTTP call which auto unsubscribes)
- No functions in templates (or else it gets called a bajillion times)
- Limited duplicate code
- Karma test for pure functions
- Integration test for UI test
- No inline styles
- No color specified in src/materialColorScheme.scss is specified again elsewhere
- Global styles that require the developer to actively use it (class styles, id styles) should have a comment that specifies a use case so that others know exactly when and what use-case to use it
  * Rationale: Saves other developers time styling new but similar components that share the same use-case. This also reduces inconsistency between components. https://gofishdigital.com/guide-design-consistency/#:~:text=Design%20consistency%20is%20the%20act,colors%20and%20fonts%20you%20use.
- Component styles should have a comment that specifies a use case that none of the global styles cover. It should also have a comment that specifies why it's unlikely for any new/future components to use it. The exception is padding/margins/layout between html elements (which is usually covered by m-1, p-1, flexlayout, etc)
  * Rationale: Prevents having inconsistent styles if a similar use-case is already covered in the global styles. https://gofishdigital.com/guide-design-consistency/#:~:text=Design%20consistency%20is%20the%20act,colors%20and%20fonts%20you%20use.

## Notifications (User Feedback)
Assume the user has an extremely slow connection.  Each HTTP request that is in response to a user action will take a lengthy time.  During this time, it may be a good idea to indicate to the user that sometime is happening.  You may use the global alert service to do this.
- Directly before the request, use the alert service's start() function
- Successful response should immediately use the alert service's simpleSuccess() or detailedSuccess() function before performing other actions
- Error response should immediately use the alert service's simpleError() or detailedError() function before performing other actions
One action, one alert sequence.

For complicated components that utilize Akita's error and loading states, those need to be set during the 3 locations mentioned above.



Warning:
Beware of cases where a single user action simultaneously triggers two requests.