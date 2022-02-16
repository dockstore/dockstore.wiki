# List of Readings

- nvm (https://github.com/nvm-sh/nvm). Basic knowledge on how to install and use.
- Basic NPM commands (https://docs.npmjs.com/cli-documentation/cli). Namely how to use "ci", "install", "ls", "update", "uninstall", "run".
- Angular (https://angular.io/docs) to skim through for general knowledge. Style guide (https://angular.io/guide/styleguide) for best practices. https://books.ninja-squad.com/angular for more knowledge (Ask around for it).
- Material Design (https://material.io/design/)
- Angular Material Design (https://material.angular.io/)
- Akita (https://datorama.github.io/akita/docs/store). In particular best practices (https://datorama.github.io/akita/docs/best-practices)
- RXJS (https://rxjs-dev.firebaseapp.com/). In particular (https://rxjs-dev.firebaseapp.com/operator-decision-tree)
- Skim over what ECMAScript is (https://en.wikipedia.org/wiki/ECMAScript)
- Linters (tslint and eslint). https://palantir.github.io/tslint/
- Cyress Integration Tests (https://docs.cypress.io/api/api/table-of-contents.html).  Best practices (https://docs.cypress.io/guides/references/best-practices.html)
- Angular Flex Layout (https://github.com/angular/flex-layout/wiki)
- CSS usage (https://adamwathan.me/css-utility-classes-and-separation-of-concerns/)
  - For those reluncant to get with times (https://frontstuff.io/in-defense-of-utility-first-css)

# Pitfalls and Best Practices
1. https://i.redd.it/vxvcr7k93y331.jpg
1. https://angular-checklist.io/default/checklist/typescript
1. All subscribed observables must be unsubscribed in some way (first(), takeUntil, etc).  Better yet, use async pipe and don't subscribe at all!
1. No complicated functions or logic in templates or else it's called a bajillion times
1. Component and template files should be as simple as possible. Majority of the business logic should be in the services.
1. Use `rel="noopener noreferrer"` for external links
1. Difficult but one user action should generally result in only one state change (all of it should be computed at once to maintain and consistent state).
1. Don't manipulate the DOM directly, that's what Angular is for.
1. Generate new components using the Angular CLI "generate" command
1. Temporarily enable Strict Null Checks in the tsconfig.json and see if new code added violates it
1. Use enums instead of strings when possible
1. Use `===` instead of `==` when applicable
1. PRs with flex layout needs to actually show the content being flexed (multiple screenshots or video or demo). Otherwise, the reviewer needs to check out the branch.
1. https://christianlydemann.com/the-most-common-cypress-mistakes/
1. If you find yourself using ng-deep and !important on a child class of Material. Try putting:
```
parentHTMLTagName.className {
  child {
    property: value
  }
}
```
in the global styles.scss and adding that class name to the parent html tag.


# Opinionated Design Best Practices
See https://github.com/dockstore/dockstore/wiki/Dockstore-Frontend-Opinionated-Style-Guide

# Questions:
1. When to use RXJS? When you're using observables (querying from Akita store)
1. When to use Akita? When it's complicated or foresee it being complicated
1. When to create another store (lazy-load) or use a global store? Easier to keep a clean state with lazy-loaded store. Sometimes more optimal to use global store but need to manually ensure a consistent state. Generally up to developer on a case by case basis.
1.
1.
1.
1.
1.
1.
1.
1.
