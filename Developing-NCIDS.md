### Adding a "common" dependency

`yarn add new-dependency [--dev]`

### Linking sister repositories as dependencies

`lerna add @my-scope-name/dependency-name --scope=@my-scope-name/package-using-dependency`

### Removing a global dependency
If there’s a dependency that all packages use but that you want to remove, Lerna has the _exec_ command that runs an arbitrary command in each package. With this knowledge, we can use _exec_ to remove a dependency on all packages.

 `lerna exec -- yarn remove dep-name`

### Referencing ncids-css in other packages in this repo
NCIDS uses uswds, and therefore references `uswds/dist/scss/**/somefile` in its scss files. Sass is smart enough to be able to find the package in node_modules, but you just need to help it a bit. You can do this by passing an array of search paths to the `includePaths` setting of sass. Our uswds has been hoisted to the root `node_modules`. It should be also noted that if you want to reference `@nciocpl/ncids-css` you also need to have the root `node_modules` in the search paths, so score. Assuming you are calling sass from the root of your package, raw sass config looks like:
```
includePaths: [
	path.join(__dirname, '../../../node_modules/@nciocpl/ncids-css/packages'), // ncids-css custom packages
	path.join(__dirname, '../../../node_modules/@nciocpl/ncids-css/uswds-packages'), // unaltered uswds packages available in NCIDS
],
```

SPECIAL NOTE: the webpack sass-loader only knows how to pass .scss file to sass. Sass still need to have the includePaths setup on it, and this is separate from webpack resolution. A great example of this is in ncids-css itself.
```
	{
		loader: 'sass-loader',
		options: {
			sassOptions: {
				includePaths: [
					path.join(__dirname, '../../../node_modules/@nciocpl/ncids-css/packages'),
					path.join(__dirname, '../../../node_modules/@nciocpl/ncids-css/uswds-packages'),
				],
			},
		},
	},
```

There is an open TODO to figure out how this all might work from an external repo consuming our package.

## Patching USWDS
> [!CAUTION]
> Patch files do not merge! So if you are rebasing from develop, and a recent commit modified the patch, you must throw away your patch and redo the patching steps.
1. `pnpm patch @uswds/uswds@3.7.1` ***Note*** this should be whatever current version NCIDS is using in package.json
   * this gives you an long folder path like `'/Users/username/ncids/node_modules/.pnpm_patches/@uswds/uswds@3.7.1'` where you need to edit.
2. Open the resulting folder in your editor and make changes
   * You can't test the changes until you commit them.
3. `pnpm patch-commit '<long folder name>'`
   * The root `package.json` file should not be modified.
   * The pnpm-lock.yml should change, but only to reflect that the contents of the patch changed. (i.e. the hash changed)
     * Technically, when the lock is being updated, bug fix versions can be bumped. So the admin reviewing should determine if it is ok.
4. Clean up your repo by deleting the temp folder `./node_modules/.pnpm_patches`

## Backstop Images
> [!IMPORTANT]
> On newer Macs (m1 and above) images created for visual regression by ***github actions*** must completely replace the existing `/reference` folder.

#### Steps to Create Reference Images

1. Go to `https://github.com/NCIOCPL/ncids/actions/workflows/generate-bs-images.yml`
   * Select the branch you wish to use under the ‘run workflow’ drop-down.
   * Wait for the process to complete, usually takes about 15/20 minutes.
2. Click on the `Generate Backstop Reference Images #xxx` that matches the branch you selected.
   * Scroll to the bottom of the page to download the `backstopjs-reference` zip file.
3. Rename the new file to `reference.zip` and extract to your local directory.
4. Fully delete the existing folder and replace your newly unzipped reference folder into its place `ncids/testing/ncids-css-testing/.backstop/`

## Publishing 
> [!IMPORTANT]
> You must be added to the [NCIOCPL](https://github.com/NCIOCPL) organization and be logged in in order to publish a new package.
>
> `npm login`:
>
> - Log in with
>    ```console
>    npm login --scope=@NCIOCPL --registry=https://npm.pkg.github.com
>    ``` 
> - You can test if you are already logged in with
>    ```console
>    npm whoami --scope=@NCIOCPL --registry=https://npm.pkg.github.com
>    ```

### Publishing a Pre-release Version (alpha build)
Alpha builds are used for ticket branches where you are trying something out. Beta's are for release branches when you are testing a release. Beta building is documented in the production release steps below.

1. Clone the repo to a new location.
2. `git checkout <your_ticket_branch>`
3. `pnpm install`
4. `lerna version --no-git-tag-version X.Y.Z-alpha.N` where X.Y.Z are the next version number in the lerna.json and N is the next alpha for the release, starting with 1. E.g., `1.2.3-alpha.1`
5. `git commit -am "trash commit"`
   * DO NOT PUSH THIS COMMIT! However, `lerna publish` won't publish with outstanding commits.
6. `lerna publish --dist-tag alpha --force-publish --no-push --yes from-package`
   * The package should show in github after a few minutes.
   * When publishing is complete, updated packages will be available at https://github.com/orgs/NCIOCPL/packages?tab=packages&q=ncids
7. Delete your clone.
8. Test. Apply bug fixes to ticket branch. Repeat.

### Publishing for Prod Release
#### Publishing Steps for Prod Release
1. Prep the release branch (**NOTE:** You must have admin access for release branches)
   1. Checkout develop
   3. `pnpm install`
   2. `git checkout -b release/vX.Y.Z`
      * Where vX.Y.Z is an actual version number, e.g., v1.2.3. (This should be greater than whatever the current version is)
   3. `lerna version --no-git-tag-version X.Y.Z` 
      * **NOTE** There is no `v` at the beginning of the version!!
   4. Update `version` element in the root package.json to reflect the new number
      * Lerna version will not bump it. 
   5. Review the changes to the package.json and lerna.json files to make sure it is only version bumping.
      * So this looks like it will change `workspace: *` to `workspace:X.Y.Z`. This should be changed back to `workspace: *` and a `pnpm install` must be run to update the lockfile (which then should end up showing 0 changes)
   6. `git commit -am "Bumping package for vX.Y.Z"`
   6. `git push -u origin release/vX.Y.Z`
      * If this fails without admin perms, push with a different branch and then ping an admin to continue on
2. Build and Test a Beta Package.
   1. Clone the repo to a new location.
   2. `git checkout release/vX.Y.Z`
   3. `pnpm install`
   4. `lerna version --no-git-tag-version X.Y.Z-beta.N` where X.Y.Z are the version number in the lerna.json and N is the next beta for the release, starting with 1. E.g., `1.2.3-beta.1`
   4. `git commit -am "trash commit"`
      * DO NOT PUSH THIS COMMIT! However, `lerna publish` won't publish with outstanding commits.
   5. `lerna publish --dist-tag beta --force-publish --no-push --yes from-package`
      * The package should show in github after a few minutes.
   6. Delete your clone.
   7. Test. Apply bug fixes to release branch. Repeat.
3. (NEED TO BE ADMIN) Merge the release to main
   1. Make a fresh clone of the repo to a temporary location
   2. `git log release/vX.Y.Z` and verify the HEAD commit hash matches what you see for that branch in github.
   3. Checkout main
      * `git checkout main`
   4. Make sure you are up to date
      * `git pull`
   3. Merge the release branch
      * `git merge --no-ff release/vX.Y.Z -m "Merging release vX.Y.Z"`
   4. Push the main branch
      * `git push`
   5. Create the release
      * `hub release create -t release/vX.Y.Z -m "vX.Y.Z Release" vX.Y.Z`
         * `hub` may return bad creds -- update your expired token `vim ~/.config/hub`
4. (NEED TO BE ADMIN) Publish the packages. This uses the version from all the package.json files and avoids running lerna version, as well as skip pushing a commit. I.E. It just publishes. (This will be done on your main branch)
   * `pnpm install`
   * `lerna publish --force-publish --no-push --yes from-package`
5. (NEED TO BE ADMIN) Merge to develop
   1. Checkout develop
      * `git checkout develop`
   2. Make sure you are up to date
      * `git pull`
   3. Merge the release branch
      * `git merge --no-ff release/vX.Y.Z -m "Merging release vX.Y.Z"`
   4. Push the main branch
      * `git push`
6. (NEED TO BE ADMIN) Remove the release branch.
7. Generate release notes
    1. Navigate to the [Releases](https://github.com/NCIOCPL/ncids/releases) page
    2. Click on 'Edit' icon
    3. Click 'Generate Release Notes' Button and Save
8. Publish the documentation site (You need access to Akamai for this) - In this section you should *really* refer to the version in package.json as the vX.Y.Z format below. (e.g., if you are automating these steps, look there)
   1. `git checkout main`
   2. Build the current-release.zip package for https://designsystem.cancer.gov/
      1. `pnpm install`
      2. `CI=true EXAMPLE_SITE_CDN_BASE_PATH=/cdn/vX.Y.Z DOCS_PREFIX_PATH=/ STORYBOOK_BASE_HREF=/storybook EXAMPLE_SITE_PUBLIC_PATH=/example-site pnpm run docs-artifact`
         * This will take a number of minutes (over 6min when I ran it) and look like it is hanging.
      3. Verify there were no errors in the build.
      4. `cp ./dist/documentation-site/downloads/ncids-vX.Y.Z.zip ./cdn-vX.Y.Z.zip`
         * This is the CDN archive for later use.
      5. `cd dist/documentation-site`
      6. `zip -r ../../current-release.zip .`
         * This will put the file in the repo root. We want this because dist is deleted before a doc-site build starts.
      7. `cd ../..` - go back to the root of the repo.
   3. Build an archive for https://designsystem.cancer.gov/past-releases/vX.Y.Z
      1. `CI=true EXAMPLE_SITE_CDN_BASE_PATH=/cdn/vX.Y.Z DOCS_PREFIX_PATH=/past-releases/vX.Y.Z STORYBOOK_BASE_HREF=/past-releases/vX.Y.Z/storybook EXAMPLE_SITE_PUBLIC_PATH=/past-releases/vX.Y.Z/example-site pnpm run docs-artifact`
      2. Verify there were no errors in the build.
      3. `cd dist/documentation-site`
      4. `zip -r ../../vX.Y.Z.zip .`
         * This will put the file in the repo root. We want this because dist is deleted before a doc-site build starts.
      5. `cd ../..` -- go back to the root of the repo
   4. Push the zips to test.
      **NOTE:** The CDN uses a different CP_CODE value. This is referred to as CDN_CP_CODE.
      1. `scp current-release.zip ${NS_HOST}:/${CP_CODE}/current-release.zip`
         * ${NS_HOST} should be the host name of the netstorage host.
         * ${CP_CODE} should be the CP Code for the storage group.
      2. `scp vX.Y.Z.zip ${NS_HOST}:/${CP_CODE}/past-releases/vX.Y.Z.zip`
         * ${NS_HOST} should be the host name of the netstorage host.
         * ${CP_CODE} should be the CP Code for the storage group.
      2. `scp cdn-vX.Y.Z.zip ${NS_HOST}:/${CDN_CP_CODE}/vX.Y.Z.zip`
         * ${NS_HOST} should be the host name of the netstorage host.
         * ${CDN_CP_CODE} should be the CP Code for the storage group **for CDN**.
      3. `ssh ${NS_HOST} cms` to connect to the host.
      4. `az2z /${CP_CODE}/current-release.zip`
         * You know the deal with `${CP_CODE}`.
         * The command should return `az2z: successfully indexed: /${CP_CODE}/current-release.zip`
      5. `az2z /${CP_CODE}/past-releases/vX.Y.Z.zip`
         * You know the deal with `${CP_CODE}` and `vX.Y.Z`.
         * The command should return `az2z: successfully indexed: /${CP_CODE}/past-releases/vX.Y.Z.zip`
      4. `az2z /${CDN_CP_CODE}/vX.Y.Z.zip`
         * **This is the CDN CP CODE!**
         * The command should return `az2z: successfully indexed: /${CDN_CP_CODE}/vX.Y.Z.zip`
      6. Clear the Akamai caches for https://designsystem-test.cancer.gov
      7. Test that https://designsystem-test.cancer.gov looks like you expect.
   4. Push the zips to prod.
      1. Go to the repo root.
      2. `scp current-release.zip ${NS_HOST}:/${CP_CODE}/current-release.zip`
         * ${NS_HOST} should be the host name of the netstorage host.
         * ${CP_CODE} should be the CP Code for the storage group.
      3. `scp vX.Y.Z.zip ${NS_HOST}:/${CP_CODE}/past-releases/vX.Y.Z.zip`
         * ${NS_HOST} should be the host name of the netstorage host.
         * ${CP_CODE} should be the CP Code for the storage group.
      2. `scp cdn-vX.Y.Z.zip ${NS_HOST}:/${CDN_CP_CODE}/vX.Y.Z.zip`
         * ${NS_HOST} should be the host name of the netstorage host.
         * ${CDN_CP_CODE} should be the CP Code for the storage group **for CDN**.
      4. `ssh ${NS_HOST} cms` to connect to the host.
      5. `az2z /${CP_CODE}/current-release.zip`
         * You know the deal with `${CP_CODE}`.
         * The command should return `az2z: successfully indexed: /${CP_CODE}/current-release.zip`
      6. `az2z /${CP_CODE}/past-releases/vX.Y.Z.zip`
         * You know the deal with `${CP_CODE}` and `vX.Y.Z`.
         * The command should return `az2z: successfully indexed: /${CP_CODE}/past-releases/vX.Y.Z.zip`
      4. `az2z /${CDN_CP_CODE}/vX.Y.Z.zip`
         * **This is the CDN CP CODE!**
         * The command should return `az2z: successfully indexed: /${CDN_CP_CODE}/vX.Y.Z.zip`
      7. Clear the Akamai caches for https://designsystem.cancer.gov
      7. Test that https://designsystem.cancer.gov looks like you expect.

#### Documenting Prod Release Issues

If a release to Production encounters an issue such that a redeployment, hotfix, patch, or significant investigative resources are required, log an item in the [Production Deployment Issue Tracker](https://nih.sharepoint.com/:x:/r/sites/NCI-OCPLPlatformSupport/_layouts/15/Doc.aspx?sourcedoc=%7B5C6BD829-CDB2-4A6A-B13A-07729615C9BC%7D&file=NCI_Digital_Platform_Prod_Issue_Tracker.xlsx&action=default&mobileredirect=true). This log will be reviewed quarterly, per KEM standards, to analyze and review the frequency and types of Production release issues we encounter in an effort to lessen their frequency and impact over time.

