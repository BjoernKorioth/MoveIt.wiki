Please post here all relevant articles, stackoverflow questions and other materials that you used for development.

## AngularFire
The documentation is here: https://github.com/angular/angularfire

For us, the database section is especially relevant: https://github.com/angular/angularfire/tree/master/docs/rtdb

### Route Guards
To make sure only logged in users can see certain pages, AngularFire provides route guards: https://github.com/angular/angularfire/blob/master/docs/auth/router-guards.md

The route guards make sure, that the auth.currentUser is initialized and set before the page is loaded. Additionally, we could make us of AngularFire's AuthState: https://fireship.io/snippets/get-angularfire-userid-as-promise/

There is an issue with those guards. I used the fix described here: https://github.com/angular/angularfire/issues/2099#issuecomment-503403712

### Dealing with Observables
How to get a value from an observable: https://stackoverflow.com/questions/37607257/rxjs-get-value-from-observable