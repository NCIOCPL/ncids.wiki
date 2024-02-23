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
2. `pnpm patch @uswds/uswds`
   * this gives you an ugly folder path like `/private/var/folders/50/y2s8mn4540g0sj58k355gp780000gn/T/caa7c17e9cbef727eaec7f67f8b67069` where you need to edit.
3. Open the resulting folder in your editor and make changes
   * You can't test the changes until you commit them.
4. `pnpm patch-commit '<horrible folder name>'`
   * The root `package.json` file should not be modified.
   * The pnpm-lock.yml should change, but only to reflect that the contents of the patch changed. (i.e. the hash changed)
     * Technically, when the lock is being updated, bug fix versions can be bumped. So the admin reviewing should determine if it is ok.

## Publishing

Publishing of the ncids-css and ncids-react packages is done by running the command:
`lerna publish`
Running the command will assist in versioning, kick off package tests, build the packages and finally publish to github.