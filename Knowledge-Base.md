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

### Getting arrays with their indices/keys
In the case of posts or goals, the ID is the key and not the property of an object. If we're using angularfire now to get a list of goals, we don't have their IDs.

To have access to the IDs, I've used something like the following:
```
// Get the database reference
this.fireDatabase.list<Goal>('/goals/' + firebase.auth().currentUser.uid);
        // Retrieve an array, but with its metadata. This is necessary to have the key available
        // An array of Goals is reconstructed using the fromFirebaseObject method
        return ref.snapshotChanges().pipe(
            map(goals => goals.map(goalPayload => (Goal.fromFirebaseObject(goalPayload.key, goalPayload.payload.val())))));
```

```snapshotChanges()``` provides much more detail. The outer ```map()``` just means that this is applied every time  the observable receives a value. The result is a list of goals, but the values are not the goals them self, but their metadata. The inner map function now takes every individual goals and reconstructs a Goal object using the key (which is now provided) and the ```val()```, which is the content of the database, so the actual goal.

This issue outline the solution: https://github.com/angular/angularfire/issues/1562