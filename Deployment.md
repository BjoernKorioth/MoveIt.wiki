## ```ionic build``` issue
There is an issue with ```ionic build```, which makes the building take forever. See [here](https://github.com/ionic-team/ionic-cli/issues/4262).

The fix is to go back to a previous angular-devkit version in the package.json ```"@angular-devkit/build-angular": "~0.801.2",```.

## 1. Merging all branches
Merge all branches into master before the deployment. Resolve merge conflicts.

## 2. Build and upload the project
Run ```$ ionic build```.

And then upload the project to firebase hosting:
```$ firebase deploy```

See [here](https://ionicframework.com/docs/angular/pwa) for more info.

PS: If you're not logged in yet as a firebase user, do so by running ```$ firebase login```

