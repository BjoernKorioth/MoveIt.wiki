## 1. Merging all branches
Merge all branches into master before the deployment. Resolve merge conflicts.

You can try to merge multiple branches at once. Git uses the "octopus" merge strategy then. Unfortunately, octopus cannot handle merge conflicts, so if a file was edited by more than one branch, the octopus merge will fail (since a merge conflict occurs and octopus cannot handle merge conflicts). You can try to figure out which branches will merge without a conflict and merge them all together at once. And then one by one, merge the branches with conflicts, so that you can resolve the conflicts.

## 2. Update all branches
Now that all changes have been merged into master, we have to fast-forward the branches to the state of the master branch. In the root folder of the project, the ```updateBranches.sh``` script will take care of this. Copy it to the parent of the project folder (e.g. copy ```/users/Konstantin/``` if the project is in ```/users/Konstantin/MoveIt```). ```cd``` to the project folder and run it from the parent folder:

```$ ../updateBranches.sh```

This will update all branches to the state of the master branch.

## 3. Build and upload the project
Run ```$ ionic build```.

And then upload the project to firebase hosting:
```$ firebase deploy```

See [here](https://ionicframework.com/docs/angular/pwa) for more info.

PS: If you're not logged in yet as a firebase user, do so by running ```$ firebase login```

## Deploying to Android
### Setting up the Device
1. Tap 7 times on the build number in your phone's settings to unlock the developer mode
2. Enable USB Debugging in the Developer mode sections in the settings
3. Connect the device with your computer

### Getting Android resources of the app
1. In case there us now android folder in the platforms folder run: ```ionic cordova platform add android```

### Run the app
1. Make sure your device is connected OR you have started an emulator started
2. enter the following command in the console: ```ionic cordova run android --prod```



## Helpful Ressources
* Cordova Manual: https://cordova.apache.org/docs/en/latest/guide/platforms/android/

### Possible Errors
#### "GetProjectMetadata" does not exist
https://stackoverflow.com/questions/60174503/job-name-getprojectmetadata-does-not-exist

#### ```ionic build``` issue
There is an issue with ```ionic build```, which makes the building take forever. See [here](https://github.com/ionic-team/ionic-cli/issues/4262).

The fix is to go back to a previous angular-devkit version in the package.json ```"@angular-devkit/build-angular": "~0.801.2",```.

