# Technical: Javascript: NCI Header Design Overview

## NCI Header Class Diagram
![High Level Header Diagram](diagrams/header-design.svg)

### NCIExtendedHeaderWithMegaMenu
This is the component class for the Extended Header with Mega Menu variant of a NCI Header. The component can be instantiated by selecting the header dom element, and providing a set of options.

### NCIExtendedHeaderWithMegaMenuOptions
This class represents the options for a NCIExtendedHeaderWithMegaMenu component. The options are

|Option| Description|
|-----| ------------|
| **useUrlForNavigationId** | This defines what should be passed to the adapters for fetching menus. If this is `true` then the HREF of the navigation link will be provided to the adapter. If this is `false` then the header will use the `data-menu-id` attribute of the navigation link instead. It is helpful to use and ID if you have some dynamic system which only allows you to fetch menu information by ID instead of a path. |
| mobileMenuSource | This should be an instance of a MobileMenuAdapter. See [Mobile Menu Adapters section below](#mobile-menu-adapters) |
| megaMenuSource | This should be an instance of a MegaMenuAdapter. |


<details>
  <summary>Original Mermaid Markup</summary>
  ```mermaid
    classDiagram
        direction TB
        NCIExtendedHeaderWithMegaMenuOptions "1" o--> "1" MobileMenuAdapter : requires
        NCIExtendedHeaderWithMegaMenuOptions "1" o--> "1" MegaMenuAdapter : requires
        NCIExtendedHeaderWithMegaMenu --> NCIExtendedHeaderWithMegaMenuOptions : uses
        class NCIExtendedHeaderWithMegaMenu {

            #new(element: HTMLElement, options: Partial~NCIExtendedHeaderWithMegaMenuOptions~)
            unregister(): void
            create(element: HTMLElement, options: Partial~NCIExtendedHeaderWithMegaMenuOptions~)$
        }

        class NCIExtendedHeaderWithMegaMenuOptions {
            <<type>>
            useUrlForNavigationId: boolean
            mobileMenuSource: MobileMenuAdapter
            megaMenuSource: MegaMenuAdapter
        }

        class MobileMenuAdapter {
            <<interface>>
            menuIdentifierProperty() : MenuFetchingProperty
            getNavigationLevel (id: number|string) : Promise~MobileMenuData~
        }

        class MegaMenuAdapter {
            <<interface>>
            menuIdentifierProperty() : MenuFetchingProperty
            getMegaMenuContent (id: number|string) : Promise~HTMLElement~
        }  
  ```
</details>

## Mobile Menu Adapters
A mobile menu adapter is a class that implements the MobileMenuAdapter interface. The design system does not force you to have to build your backend systems in any specific way. You can build a mobile menu adapter that fetches the data for the mobile menu however your site needs it to be fetched. The only thing we require is that the menu information conform to a NavItem structure item and only be the data for a single "level" within the navigation. (i.e. not the entire navigation tree)

## Mega Menu Adapters
A mega menu adapter is a class that implements the MegaMenuAdapter interface. The design system does not force you to have to build your backend systems in any specific way. You can build a mega menu adapter that fetches the data for your menus however your site needs it to be fetched. The only thing we require is that you return the HTML for the mega menu contents prebuilt using the correct design system elements.

### Sequence
![Sequence Diagram for Megamenu Fetching](diagrams/megamenu-sequence.svg)

<details>
  <summary>Original Mermaid Markup</summary>
  ```mermaid
    sequenceDiagram
        actor Visitor
        Visitor->>Web Page: load
        Web Page->>+NCIExtendedHeaderWithMegaMenu: create()
        Visitor->>Web Page: click primary navigation item
        Web Page->>NCIExtendedHeaderWithMegaMenu: handle click event
        NCIExtendedHeaderWithMegaMenu->>megaMenuAdapter: getMegaMenuContent(id or url)
        megaMenuAdapter-)Remote Data Source: Fetch Data
        Remote Data Source-->>megaMenuAdapter: data
        megaMenuAdapter->>NCIExtendedHeaderWithMegaMenu: HtmlElement
        NCIExtendedHeaderWithMegaMenu-->>Web Page: Open Mega Menu Overlay
        NCIExtendedHeaderWithMegaMenu-->>Web Page: Display Html from adapter
  ```
</details>
