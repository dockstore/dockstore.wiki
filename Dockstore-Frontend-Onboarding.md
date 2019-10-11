# List of Readings

- nvm (https://github.com/nvm-sh/nvm). Basic knowledge on how to install and use.
- Basic NPM commands (https://docs.npmjs.com/cli-documentation/cli). Namely how to use "ci", "install", "ls", "update", "version", "uninstall", "run".
- Angular (https://angular.io/docs) to skim through for general knowledge. Style guide (https://angular.io/guide/styleguide) for best practices.
- Material Design (https://material.io/design/)
- Akita (https://netbasal.gitbook.io/akita/). In particular best practices (https://netbasal.gitbook.io/akita/general/best-practices)
- RXJS (https://rxjs-dev.firebaseapp.com/). In particular (https://rxjs-dev.firebaseapp.com/operator-decision-tree)
- Skim over what ECMAScript is (https://en.wikipedia.org/wiki/ECMAScript)
- Linters (tslint and eslint). https://palantir.github.io/tslint/
- Cyress Integration Tests (https://docs.cypress.io/api/api/table-of-contents.html).  Best practices (https://docs.cypress.io/guides/references/best-practices.html)

# Pitfalls and Best Practices
- https://i.redd.it/vxvcr7k93y331.jpg
- All subscribed observables must be unsubscribed in some way (first(), takeUntil, etc).  Better yet, use async pipe and don't subscribe at all!
- No complicated functions or logic in templates or else it's called a bajillion times
- Component and template files should be as simple as possible. Majority of the business logic should be in the services.
- Use `rel="noopener noreferrer"` for external links
- Difficult but one user action should generally result in only one state change (all of it should be computed at once to maintain and consistent state).
- Don't manipulate the DOM directly, that's what Angular is for.
- Generate new components using the Angular CLI "generate" command
- Temporarily enable Strict Null Checks in the tsconfig.json and see if new code added violates it

# Opinionated Design Best Practices
See https://github.com/dockstore/dockstore/wiki/Dockstore-Frontend-Opinionated-Style-Guide


