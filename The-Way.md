This page is going to cover our naming conventions and processes. Basically, it is the central place to hold information that is vital to working on the NCI Design System.

## Definitions
* Variant - a different visual display of a component, such as a big, medium and slim footer. A more technical description is that this is a BEM Block class, as well as the BEM Modifications of that BEM Block class.
  * For example, the footer (`.usa-footer`) has 3 variants: Big (modification) (`.usa-footer--big`), Medium (block) (`.usa-footer`) and Slim (modification) (`.usa-footer--slim`) footers.

## Naming Conventions

### CSS
We will follow the [USWDS naming conventions](https://designsystem.digital.gov/documentation/developers/#css-architecture) for CSS with some modifications.
* USWDS follows [BEM](http://getbem.com/naming/), and so do we. (Just pointing it out as it is important to know)
* USWDS prefixes classes with `usa`. We will use `nci` for any new BEM blocks we create such as `.nci-newcoolblock`
  * We would NOT prefix any classes that would need to be `.usa-*` in order to follow BEM naming. (Such as Blocks and Modifications) 
* BEM Modifications should start with `nci` as part of the modifier name. (e.g. `.usa-footer--nci-superfantasic`) This will allow us to differentiate our Modifications from the USWDS modifications.
* When we are making our own spin on a USWDS variant, we should include the variant in the name. For example the NCI version of the Big Footer variant should be `.usa-footer--nci-big`.
 
## Process

