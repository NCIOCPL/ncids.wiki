# The following will be the structure for the Storybook. It will be reflected in the NCIDS for All Documentation Site and Figma files for consistency in the user experience.

**For each component, there should be a Default, followed by its variants/modifiers. If necessary for the components, also group any examples together and group any test cases together. Use your best judgement as to what is most beneficial for the end user to interact with**

## Definitions

* **Default**: The component without any variants or modifiers, e.g. `site alert`
* **Variants**: The same component, but with enough structural HTML changes it becomes special. It's purpose does not change, so it does not warrant a new component. E.g., `slim site alert`
* **Modifiers**: Modifications that can be applied to any of the variants. E.g. `emergency default site alert`, `info slim slit alert`
* **Test Cases**: Any component variation with any modifiers that may be missing. Patterns will go here. E.g. `Dismissible emergency site default alert with two column links` 

## Example structure

### NCIDS

* Component 
  * Default
  * Variants
  * Modifiers
  * Test Cases
    * Cgov - when there is a strong need to test Cgov HTML with NCIDS JS
    * USWDS - when there is a need to test USWDS HTML with NCIDS JS

### USWDS Passthroughs

* USWDS
  * Components
    * ??? - Duplication of USWDS stories


## Components

<details>
<summary>📁 Accordion<sup>**</sup></summary>

* 📁 Default
  * Default
  * Default - Multiselectable
* 📁 Variants
  * 📁 Bordered
    * Bordered
    * Bordered - Multiselectable
* 📁 Test Cases
  * 📁 Basic HTML
    * Nested Example
    * No JS
  * 📁 Cancer.gov HTML
    * Sample Article
    * Nested
    * No JS
  * 📁 USWDS
    * 
</details>

<details>
<summary>📁 Autocomplete</summary>

* 📁 Default
  * [Match Enabled](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-autocomplete--default)
  * [Match Disabled](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-autocomplete--match-disabled)
* 📁 Test Cases
  * No JS

</details>

<details>
<summary>📁 Banner</summary>

* 📁 Default
  * [English without Language Toggle](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-banner--nci-banner)
  * Spanish without Language Toggle
  * [English with Language Toggle](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-banner--nci-banner-with-language-toggle)
  * [Spanish with Language Toggle](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-banner--spanish-nci-banner-with-language-toggle)

</details>

<details>
<summary>📁 Breadcrumb</summary>

* 📁 Default
  * [Default](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-breadcrumb--default)
* 📁 Variants
  * 📁 Wrap
    * [Wrap](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-breadcrumb--wrap)
* 📁 Test Cases
  * Default with Very Long Content
  * Wrap with Very Long Content
</details>

<details>
<summary>📁 Button</summary>

* :file_folder: Default
  * Default Button (Primary, Secondary, Accent Cool, Accent Warm, Base)
  * Default Anchor (Primary, Secondary, Accent Cool, Accent Warm, Base)
* :file_folder: Modifiers
  * :file_folder: Size
    * :file_folder: Big
      * [Big Button](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-button--big) (Primary, Secondary, Accent Cool, Accent Warm, Base, Outline Primary, Outline Secondary, Outline Inverse)
      * Big Anchor (Primary, Secondary, Accent Cool, Accent Warm, Base, Outline Primary, Outline Secondary, Outline Inverse)
    * :file_folder: Small
      * [Small Button](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-button--nci-small) (Primary, Secondary, Accent Cool, Accent Warm, Base, Outline Primary, Outline Secondary, Outline Inverse)
      * Small Anchor (Primary, Secondary, Accent Cool, Accent Warm, Base, Outline Primary, Outline Secondary, Outline Inverse)
  * :file_folder: Full Width
    * [Full Width Button](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-button--nci-full-width)  (Primary, Secondary, Accent Cool, Accent Warm, Base, Outline Primary, Outline Secondary, Outline Inverse)
    * Full Width Anchor  (Primary, Secondary, Accent Cool, Accent Warm, Base, Outline Primary, Outline Secondary, Outline Inverse)
  * :file_folder: Icon
    * :file_folder: Icon, left
      * [Icon, left Button](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-button--icon-button)  (Primary, Secondary, Accent Cool, Accent Warm, Base, Outline Primary, Outline Secondary, Outline Inverse)
      * Icon, left Anchor  (Primary, Secondary, Accent Cool, Accent Warm, Base, Outline Primary, Outline Secondary, Outline Inverse)
    * :file_folder: Icon, right
      * Icon, right Button  (Primary, Secondary, Accent Cool, Accent Warm, Base, Outline Primary, Outline Secondary, Outline Inverse)
      * Icon, right Anchor  (Primary, Secondary, Accent Cool, Accent Warm, Base, Outline Primary, Outline Secondary, Outline Inverse)
* :file_folder: Variants
  * :file_folder: Outline
    * Outline Button (Outline Primary, Outline Secondary, Outline Inverse)
    * Outline Anchor (Outline Primary, Outline Secondary, Outline Inverse)
  * :file_folder: Unstyled
    * Unstyled (Default; Big; Small; Full Width; Icon, Left; Icon, Right)
* :file_folder: Test Cases
  * Unsupported Outline Colors (Primary, Secondary, Accent Cool, Accent Warm, Base)
</details>

<details>
<summary>📁 Card</summary>

* 📁 Default
  * [Default](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-card--default)
  * [Card Group](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-card--card-row)
* 📁 Test Cases
  * [Card In Text Right](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-card--card-in-text-right)
  * [Card in Text Left](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-card--card-in-text-left)
  * Card Group without Description
</details>


<details>
<summary>📁 Collection</summary>

* 📁 Default
  * Default
  * Media
  * Calendar
* 📁 Variants
  * Condensed

</details>

<details>
<summary>📁 CTA Strip</summary>

* 📁 Default
  * [Default](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-cta-strip--default)
* 📁 Test Cases
  * [Default Long](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-cta-strip--default-long)
  * [Default Spanish](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-cta-strip--default-spanish)
</details>

<details>
<summary>📁 Footer</summary>

* 📁 Variants
  * 📁 NCI Big
    * [English](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-footer--nci-big)
    * Spanish
* 📁 Test Cases
  * [NCI Big No JS](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-footer--nci-big-initial)
  * Back to top
</details>

<details>
<summary>📁 Guide Card</summary>

* 📁 Default
  * Default
  * Card Group
* 📁 Variants
  * 📁 Guide Card with Image and Description
    * Have Guide Card with Image and Description as a single card w/o a heading
    * [Title Aligned Card Group](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-guide-card--guide-card-with-image-and-description&globals=backgrounds.value:!hex(F8F8F8))
* 📁 Test Cases
  * Guide Card with Image and Description without Description
  * Guide Card with Image and Description without Image
  * Title Aligned Card Group without Description
  * Title Aligned Card Group without Image
</details>

<details>
<summary>📁 Header</summary>

* 📁 Default
  * Default English
  * Default Spanish
* 📁 Variants
  * Header with Mega Menu English
  * Header with Mega Menu Spanish
* 📁 Test Cases
  * 📁 Default
    * No JS
    * 📁 Logos
      * [CBIIT](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-header--nci-extended-logo-cbiit)
      * [DCEG](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-header--nci-extended-logo-dceg)
      * [DCCPS](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-header--nci-extended-logo-dccps)
      * [Mypart](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-header--nci-extended-logo-mypart)
  * 📁 Header with Mega Menu
    * No JS
    * [No Search Field](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-header--nci-extended-desktop-no-search-field)
    * [Long Primary Link](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-header--nci-extended-desktop-primary-current-link)
    * [Long Primary Button](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-header--nci-extended-desktop-longer-primary-item)
    * [2 Items Navigation](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-header--nci-extended-desktop-2-primary-items)
    * [Too Many Items Navigation](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-header--nci-extended-desktop-bad-primary-nav)

</details>

<details>
<summary>📁 Hero</summary>

* 📁 Default
  * [Without button](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-hero--default)
  * [With Button](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-hero--with-button)
* 📁 Modifiers
  * 📁 Dark 
    * [Dark without button](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-hero--dark)
    * [Dark with Button](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-hero--dark-with-button)
* 📁 Variants
  * [With CTA Strip](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-hero--with-cta)
* 📁 Test Cases
  * 📁 With CTA
    * [With CTA Long](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-hero--with-cta-long)
    * [With CTA Spanish](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-hero--with-cta-spanish)
</details>

<details>
<summary>📁 List</summary>

* 📁 Default
  * Ordered List
  * Unordered List
* 📁 Modifiers
  * Two-Column List (Note: This needs to be created)
  * Unstyled List

</details>

<details>
<summary>📁 Promo Block</summary>

* 📁 Default
  * [Default](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-promo-block--light)
* 📁 Modifiers
  * 📁 Dark Theme
    * Default
    * With Image
  * 📁 Alternating Image Right
    * With Image
    * Dark Theme With Image
* 📁 Variants
  * [With Image](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-promo-block--light-with-image)
* 📁 Test Cases
  * Default No Description
  * Default With Image No Description
</details>

<details>
<summary>📁 Side Navigation</summary>

* 📁 Default
  * [Default](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-sidenav--nci-sidenav)
* 📁 Test Cases
  * [L1 Long Titles](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-sidenav--nci-sidenav-long-titles)
  * [Cancergov Full](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-sidenav--nci-sidenav-full)
</details>

<details>
<summary>📁 Site Alert</summary>

* 📁 Default
  * Default
  * Dismissible
* 📁 Modifiers
  * 📁 Emergency
    * Emergency default
    * Emergency slim
    * Dismissible emergency default
    * Dismissible emergency slim
  * 📁 Info
    * Info default
    * Info slim
    * Dismissible info default
    * Dismissible emergency slim
* 📁 Variants
  * Slim
  * Dismissible
* 📁 Test Cases
  * Emergency default with two column list
  * Info default with two column list
</details>

<details>
<summary>📁 Skipnav</summary>

* 📁 Default
  * [Default English](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-skipnav--default)
  * Default Spanish

</details>

<details>
<summary>📁 Summary Box</summary>

* 📁 Default
  * Default
* 📁 Test Cases
  * Summary Box Row
</details>

-----------------------------------------

## NCI Components (old)

<details>
  <summary><h3>nci-autocomplete</h3></summary>

* Default
  * [Match Enabled](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-autocomplete--default)<sup>†</sup>
  * [Match Disabled](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-autocomplete--match-disabled)<sup>†</sup>
* Test Cases
    * [Below Min](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-autocomplete--below-min)<sup>††</sup>
    * [Min Msg](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-autocomplete--min-msg)<sup>††</sup>
    * [Suggestions](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-autocomplete--suggestions)<sup>††</sup>
    * [Option Highlighted](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-autocomplete--option-highlighted)<sup>††</sup>
</details>

<details>
  <summary><h3>nci-card</h3></summary>

* [Default](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-card--default)
* Test Cases
  * [Card Row](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-card--card-row)
    * Should probably get moved to patterns?
  * [Card In Text Right](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-card--card-in-text-right)
  * [Card in text left](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-card--card-in-text-left)
</details>

<details>
  <summary><h3>Collection</h3></summary>

* Default
  * Example (no media or calendar)
  * Example with media
  * Example with calendar
* Variants
  * Condensed
* ~Modifers~
* Test Cases
  * USWDS Default
  * USWDS Fancy
  * USWDS Media
  * USWDS Only Headers
</details>

<details>
  <summary><h3>nci-cta-strip</h3></summary>

* [Default](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-cta-strip--default)
* Test Cases
    * [Default Long](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-cta-strip--default-long)
    * [Default Spanish](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-cta-strip--default-spanish)
</details>

<details>
  <summary><h3>nci-guide-card</h3></summary>

* [Default](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-guide-card--default)
* With Image and Description
  * This does not exist. TBH, we have not ever presented one of these without being in the weird grid.
* Test Cases
  * Default
    * [Guide Card Row](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-guide-card--guide-card-row)
       * patterns?
  * with Image and Description
    * [2 Guide Card With Image And Description](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-guide-card--guide-card-with-image-and-description)
       * patterns?
</details>

<details>
  <summary><h3>nci-header<sup>*</sup></h3></summary>

* Header Extended
  * English Example<sup>†</sup>
    * NOTE: This would use the auto-initializer with default sources.
    * I think this would be [NCI Extended Desktop No Js](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-header--nci-extended-desktop-no-js)
  * Mega Menu Example<sup>†</sup>
    * NOTE: This would be our configuration with the fancy sources.
    * I think this replaces [NCI Extended Desktop Default](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-header--nci-extended-desktop-default) using similar html to [NCI Extended Desktop No Js](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-header--nci-extended-desktop-no-js)
  * Spanish Example<sup>†</sup>
    * Maybe this is [NCI Extended Desktop NCI Logo ES](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-header--nci-extended-desktop-nci-logo-es)
* Test Cases
  * Header Extended
    * [NCI Extended Desktop No Search Field](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-header--nci-extended-desktop-no-search-field)<sup>†</sup>
      * This tests the header without a search.
    * [NCI Extended Desktop Primary Current Button](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-header--nci-extended-desktop-primary-current-button)<sup>††</sup>
    * [NCI Extended Desktop Primary Current Link](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-header--nci-extended-desktop-primary-current-link)<sup>†</sup>
      * NOTE: This should have its name updated. This is an example of a long navigation item that is not a mega menu when there is a mega menu.
    * [NCI Extended Desktop Primary Active Mega Menu](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-header--nci-extended-desktop-primary-active-mega-menu)<sup>††</sup>
    * [NCI Extended Desktop Primary Active Mega Menu Wrap](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-header--nci-extended-desktop-primary-active-mega-menu-wrap)<sup>††</sup>
    * [NCI Extended Desktop NCI Logo EN](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-header--nci-extended-desktop-nci-logo-en)<sup>††</sup>
    * [NCI Extended Desktop Longer Primary Item](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-header--nci-extended-desktop-longer-primary-item)<sup>†</sup>
    * [NCI Extended Desktop 2 Primary Items](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-header--nci-extended-desktop-2-primary-items)<sup>†</sup>
    * [NCI Extended Desktop Search](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-header--nci-extended-desktop-search)<sup>††</sup>
      * NOTE: IDK why this exists versus the other examples, even in our non-js world.
    * [NCI Extended Desktop Search Clear](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-header--nci-extended-desktop-search-clear)<sup>††</sup>
    * [NCI Extended Desktop Bad Primary Nav](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-header--nci-extended-desktop-bad-primary-nav)<sup>†</sup>
    * [NCI Extended Mobile Default](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-header--nci-extended-mobile-default)<sup>††</sup>
    * [NCI Extended Mobile First Level](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-header--nci-extended-mobile-first-level)<sup>††</sup>
    * [NCI Extended Mobile Hover](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-header--nci-extended-mobile-hover)<sup>††</sup>
    * [NCI Extended Mobile Second Level](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-header--nci-extended-mobile-second-level)<sup>††</sup>
    * [NCI Extended Mobile Active Section](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-header--nci-extended-mobile-active-section)<sup>††</sup>
    * [NCI Extended Mobile Active Section Root](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-header--nci-extended-mobile-active-section-root)<sup>††</sup>
    * [Logo CBIIT](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-header--nci-extended-logo-cbiit)<sup>†</sup> (This should use the auto-initializer with default sources)
    * [Logo DCEG](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-header--nci-extended-logo-dceg)<sup>†</sup> (This should use the auto-initializer with default sources)
    * [Logo DCCPS](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-header--nci-extended-logo-dccps)<sup>†</sup> (This should use the auto-initializer with default sources)
    * [Logo Mypart](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-header--nci-extended-logo-mypart)<sup>†</sup> (This should use the auto-initializer with default sources)
</details>

<details>
  <summary><h3>nci-hero</h3></summary>

* Default
  * [Example without button](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-hero--default)
  * [Example with Button](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-hero--with-button)
* [With Cta](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-hero--with-cta)
* Dark
  * [Dark without button](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-hero--dark)
  * [Dark With Button](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-hero--dark-with-button)
* Test Cases
  * With CTA
    * [With Cta Long](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-hero--with-cta-long)
    * [With Cta Spanish](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-hero--with-cta-spanish)
</details>

<details>
  <summary><h3>Promo Block</h3></summary>

* Default
  * [Default (Light)](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-promo-block--light)
* Variants
  * [With Image (Light)](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-promo-block--light-with-image)
* Modifiers  
  * [Dark Theme](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-promo-block--dark)
    * Have both with and without Image variants ([Dark, With Image](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-promo-block--with-image))
    * The current story is HORRIBLY named. (Dark, with Image is named "With Image")
  * With Image, Alternating
    * Light Theme is missing
    * Have both components (Light and [Dark, With Image, Alternating](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-promo-block--with-image-alternating)) on the page
* Test Cases
    * [Dark, With Image, No Description](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-promo-block--dark-no-description)
    * [Dark No Description](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-nci-promo-block--dark-no-image-no-description)
</details>

<details>
  <summary><h3>usa-sign-up (Formerly known as nci-subscribe)</h3></summary>

We need to figure out what to do about this. It is not exactly a standalone component. It exists in the usa-footer. So we should probably consider deleting the documentation site page, or fixing this issue.
</details>

<details>
  <summary><h3>usa-banner<sup>*</sup></h3></summary>

* NCI Banner
  * [Example without Language Toggle](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-banner--nci-banner)
  * Should we have a Spanish example without language toggle?
  * [English Example with Language Toggle](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-banner--nci-banner-with-language-toggle)
  * [Spanish Example with Language Toggle](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-banner--spanish-nci-banner-with-language-toggle)
</details>

<details>
  <summary><h3>usa-breadcrumb</h3></summary>

* [Default](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-breadcrumb--default)
* [Wrap](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-breadcrumb--wrap)
* Test Cases
    * Create test case with really long content
</details>

<details>
  <summary><h3>Button</h3></summary>

* Default (Filled)
  * [Primary](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-button--button)
  * [Secondary](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-button--secondary)
  * [Accent Cool](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-button--accent-cool)
  * [Accent Warm](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-button--accent-warm)
  * [Base](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-button--base)
* Variants
  * Outline
    * [Outline, Primary](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-button--outline)
    * [Outline, Secondary](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-button--outline-secondary)
    * [Outline, Inverse](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-button--outline-inverse)
      * This needs to be updated to have a black background
  * [Unstyled](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-button--unstyled)
* Modifers
  * Size
    * [Big](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-button--big)
    * [NCI Small](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-button--nci-small)
      * This needs to be updated to not make it green
  * Full-width
  * Icon
    * Icon, left
    * Icon, right
* Test Cases
  * Button element
  * Anchor element
  * Outline + modifiers
  * Unstyled + modifiers
</details>

<details>
  <summary><h3>usa-footer<sup>*</sup></h3></summary>

* NCI Big
  * English Example<sup>†</sup>
    * This is either:
      * [NCI Big](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-footer--nci-big)
      * [NCI Big Initial](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-footer--nci-big-initial)
    * I can't see a difference between the two.
  * Spanish Example
    * We should make a Spanish example, as we have a test for a Spanish back to top on an English footer...
* Test Cases
  * [NCI Big Sign Up Error](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-footer--nci-big-sign-up-error)<sup>††</sup>
  * [NCI Big Back To Top](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-footer--nci-big-back-to-top)<sup>††</sup>
  * [NCI Big Back To Top Es](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-footer--nci-big-back-to-top-es)<sup>
</details>

<details>
  <summary><h3>usa-intro</h3></summary>

This should probably move to the uswds pass throughs. IDK why it is here.
</details>

<details>
  <summary><h3>usa-section</h3></summary>

* [Default (Transparent)](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-section--default)
* [Section Light](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-section--section-light)
* [Section Dark](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-section--section-dark)
</details>

<details>
  <summary><h3>usa-sidenav<sup>*</sup></h3></summary>

* [NCI Sidenav](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-sidenav--nci-sidenav)
* Test Cases
  * NCI Sidenav
    * [NCI Sidenav Level 1](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-sidenav--nci-sidenav-level-1)
      * IDK what this test is really for that the others do not cover.
    * [NCI Sidenav Level 2](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-sidenav--nci-sidenav-level-2)
      * IDK what this test is really for that the others do not cover.
    * [NCI Sidenav Level 3](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-sidenav--nci-sidenav-level-3)
      * IDK what this test is really for that the others do not cover.
    * [NCI Sidenav Long Titles](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-sidenav--nci-sidenav-long-titles)
    * [NCI Sidenav Full](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-sidenav--nci-sidenav-full)
      * Should probably rename this to "www example"
</details>

<details>
  <summary><h3>usa-site-alert<sup>*</sup></h3></summary>

This is another one of those "our very first component" and we should really re-evaluate some of our life choices. I dare say the component is kind of broken and we should look at patching or replacing some of the USWDS defaults. This should really have a modifier for size, Standard or Slim and a modifier for colors. The colors should probably behave like USWDS.

* Default
  * this is not a story, it does exist, and probably should be replaced with NCI Standard Info.
* NCI Standard Info
  * This does not have a story. It is a bland gray.
* [NCI Standard Info Initial](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-site-alert--nci-standard-info-initial)<sup>†</sup>
  * Technically this is the NCI Standard size modifier with the NCI Info color modifier.
* [NCI Standard Emergency Initial](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-site-alert--nci-standard-emergency-initial)<sup>†</sup>
  * Same comment as above
* [NCI Slim Info](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-site-alert--nci-slim-info)
* [NCI Slim Emergency](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-site-alert--nci-slim-emergency)
* Test Cases
  * [NCI Slim Emergency With Close](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-site-alert--nci-slim-emergency-with-close)<sup>††</sup>
    * This needs to be exampled some way with the NCI Slim Info. It is an option passed to the Javascript that enables the thing.
  * [NCI Standard Emergency](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-site-alert--nci-standard-emergency)<sup>††</sup>
    * this should be renamed to collapsed or something as that is what it is.
  * [NCI Standard Emergency With Close](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-site-alert--nci-standard-emergency-with-close)<sup>††</sup>
    * This needs to be exampled some way with the NCI Slim Info. It is an option passed to the Javascript that enables the thing.
  * [NCI Standard Emergency Expanded](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-site-alert--nci-standard-emergency-expanded)<sup>††</sup>
  * [NCI Standard Emergency Expanded With Close](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-site-alert--nci-standard-emergency-expanded-with-close)<sup>††</sup>
  * [NCI Slim Info With Close](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-site-alert--nci-slim-info-with-close)<sup>††</sup>
    * This needs to be exampled some way with the NCI Slim Info. It is an option passed to the Javascript that enables the thing.
  * [NCI Standard Info](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-site-alert--nci-standard-info)<sup>††</sup>
    * this should be renamed to collapsed or something.
  * [NCI Standard Info With Close](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-site-alert--nci-standard-info-with-close)<sup>††</sup>
    * This too needs some sort of way to show closable.
  * [NCI Standard Info Expanded](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-site-alert--nci-standard-info-expanded)<sup>††</sup>
  * [NCI Standard Info Expanded With Close](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-site-alert--nci-standard-info-expanded-with-close)<sup>††</sup>
</details>

<details>
  <summary><h3>usa-skipnav</h3></summary>

* [Default](https://designsystem-dev.cancer.gov/develop/storybook/?path=/story/components-usa-skipnav--default)
</details>

**LEGEND**
* <sup>*</sup>This class has no default yet
* <sup>†</sup>Storybook needs JS enabled.
* <sup>††</sup>Story should be deleted once JS is enabled.

## Design-Tokens

## Templates

## USWDS Components