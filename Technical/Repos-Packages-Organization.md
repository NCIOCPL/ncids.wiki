# Design System Repos, Packages and Publishing

[[/assets/diagrams/NCI_DS_Deped-Design System Repos.png|Design System Organization Diagram]]

## Repository: ncids
This is the main NCI Design System repository and contains the CSS, React Components and documentation web site. This is a monorepo using Lerna to manage the sub-packages. This is being setup as a Lerna monorepo in order to help with dependency management, easier issue tracking, allowing cross package updates in a single commit and easier versioning.

### ncids-css
This is the main CSS. This is the basis for all NCI Design System implementations, e.g. React, VanillaJS, etc. The npm package will be published to the NCIOCPL organization's GitHub registry. The storybook output will be published to a subdirectly under the designsystem.cancer.gov site. This repository depends on the USWDS package.

There are 3 use cases for this lerna package:
1. The ncids-css published as a minified CSS file to a CDN so that simple sites can include the css file directly in their HTML.
2. Installing the npm package locally and just pulling in all the CSS
2. Installing the npm package locally and using the SASS partials directly in other projects to selectively import needed items. (Such as what we may do in other packages)

### ncids-js
This is the implementation for VanillaJS components. Any site/application built using these components must also include ncids-css. The npm package will be published to the NCIOCPL organization's GitHub registry. The storybook output will be published to a subdirectly under the designsystem.cancer.gov site.

There are 2 use cases for this lerna package:
1. The ncids-js published as a minified js file to a CDN (along with unminified or with source maps?) so that simple sites can include the js file directly in their HTML.
2. Installing the npm package and importing the various modules individually as needed. (See the note below as to how this may change)

>**_NOTE:_** We are currently discussing if this should be a sub-lerna and each individual component should be its own lerna/npm package. This way you only `npm install` those packages you need. If this occurs, we would still keep this package for those without build systems they could still download the entire JS collection.

### ncids-react
This is the implementation for React components. The npm package will be published to the NCIOCPL organization's GitHub registry. Any site/application built using these components must also include ncids-css. The storybook output will be published to a subdirectly under the designsystem.cancer.gov site.

>**_NOTE:_** We are currently discussing if this should be a sub-lerna and each individual component should be its own lerna/npm package. This way you only `npm install` those packages you need. If this occurs, we would most likely remove this package. (Although we may keep it to easily publish out the Storybook files from all of the sub-packages)

### docs
This is a Gatsby generated site containing the guidance, background, and technical information for the elements of the design system. Documentation should cover overall CSS, VanillaJS and React components. Documentation pages will be written in MDX (Markdown + JSX Components) format. The web site will be published to the future designsystem.cancer.gov.

## Repository: ncids-drupal-theme-base
This is a Drupal 8 base theme that uses the css & vanilla js packages and provides common field templates and blocks. This is not contained in the monorepo. This will parallel the USWDS Drupal base theme in its setup. 

## Publishing 

### Publishing a Beta Version
You must be added to the [NCIOCPL](https://github.com/NCIOCPL) organization and be logged in in order to publish a new package.

`npm login`:

- Log in with
    ```console
    npm login --scope=@NCIOCPL --registry=https://npm.pkg.github.com
    ``` 
- You can test if you are already logged in with
    ```console
    npm whoami --scope=@NCIOCPL --registry=https://npm.pkg.github.com
    ``` 

Creating a new version

From ncids root:

1. Make sure branch is up to date with remote 
    ```console
    git pull --rebase
    ```

2. Version release,  where X, Y, Z and DD are numbers. Whatever this is, it must be unique.
    ```console
    lerna version --no-git-tag-version X.Y.Z-alpha.DD
    ```

    - Select Custom Version
    - Type the new version, bump current version via semantic versioning
    

3. Publish package
    ```console
    lerna publish --dist-tag beta --force-publish --no-push --yes from-package
    ```
    > NOTE: This will update the package.json files everywhere. Try not to commit those changes - we don't want a bunch of commits littering our history just for beta version bumps.
4. Commit the files temporarily. DO NOT PUSH.
3. When publishing is complete, updated packages will be available at https://github.com/orgs/NCIOCPL/packages?tab=packages&q=ncids

### Publishing for Prod Release
#### Publishing Steps for Prod Release
1. Prep the release branch (**NOTE:** You must have push access for release branches)
   1. Checkout develop
   2. `git checkout -b release/vX.Y.Z`
      * Where vX.Y.Z is an actual version number, e.g., v1.2.3. (This should be greater than whatever the current version is)
   3. `lerna version --no-git-tag-version X.Y.Z` 
      * **NOTE** There is no `v` at the beginning of the version!!
   4. Update `version` element in the root package.json to reflect the new number
      * Lerna version will not bump it. 
   5. Review the changes to the package.json and lerna.json files to make sure it is only version bumping.
   6. `git commit -m "Bumping package for vX.Y.Z"`
   6. `git push -u origin release/vX.Y.Z`
2. Build and Test a Beta Package.
   1. Clone the repo to a new location.
   2. `git checkout release/vX.Y.Z`
   3. `lerna bootstrap -- --frozen-lockfile`
   4. `lerna version --no-git-tag-version X.Y.Z-beta.N` where X.Y.Z are the version number in the lerna.json and N is the next beta for the release, starting with 1. E.g., `1.2.3-beta.1`
   5. `lerna publish --force-publish --no-push --yes from-package`
      * The package should show in github after a few minutes.
   6. Delete your clone.
   7. Test. Apply bug fixes to release branch. Repeat.
3. Merge the release to main
	 1. Checkout main
	    * `git checkout main`
	 2. Make sure you are up to date
	    * `git pull`
	 3. Merge the release branch
      * `git merge --no-ff release/vX.Y.Z -m "Merging release vX.Y.Z"`
	 4. Push the main branch
	    * `git push`
	 5. Create the release
	    * `hub release create -t release/vX.Y.Z -m "vX.Y.Z Release" vX.Y.Z`
4. Publish the packages. This uses the version from all the package.json files and avoids running lerna version, as well as skip pushing a commit. I.E. It just publishes.
   * `lerna bootstrap -- --frozen-lockfile`
   * `lerna publish --force-publish --no-push --yes from-package`
5. Merge to develop (NEED TO BE ADMIN)
	 1. Checkout develop
	    * `git checkout develop`
	 2. Make sure you are up to date
	    * `git pull`
	 3. Merge the release branch
      * `git merge --no-ff release/vX.Y.Z -m "Merging release vX.Y.Z"`
	 4. Push the main branch
	    * `git push`
6. Remove the release branch.
7. Generate release notes
    1. Navigate to the [Releases](https://github.com/NCIOCPL/ncids/releases) page
    2. Click on 'Edit' icon
    3. Click 'Generate Release Notes' Button and Save
