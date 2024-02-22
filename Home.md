## Links for NCIDS Devs
* [Development Environment Setup](https://github.com/NCIOCPL/ncids/wiki/Dev-Setup-for-NCIDS-Mono-Repo) -- How to setup your computer.
* [Development Tasks](https://github.com/NCIOCPL/ncids/wiki/Developing-NCIDS) -- Common tasks and steps to perform them.
* ["The Way"](https://github.com/NCIOCPL/ncids/wiki/The-Way) -- This covers naming conventions and other standards.
* [Our package organization](https://github.com/NCIOCPL/ncids/wiki/Repos-Packages-Organization) - This covers what the monorepo contains and where things get published to.

## Browser Support
Browser support for the web site is is driven by [browserlist](https://github.com/browserslist/browserslist), which is a "service" that collects up global browser usage. This is then used by the build process to determine which newer CSS and JS features can be used. (which usually results in a smaller set of assets) 

The NCIDS Browser Support:
* Greater than 1% usage
* Only the last 2 versions of a given browser
* Not considered a dead browser
* Not IE 11. (Which as of this writing, might be a dead browser now)

This is inline with the USWDS browser checking. Except they still have IE 11, and they are stricter with > 2% usage.
