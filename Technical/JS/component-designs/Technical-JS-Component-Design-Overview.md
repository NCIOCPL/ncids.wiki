# Technical: Javascript: Component Design Overview

## Background
The USWDS uses the [receptor](https://www.npmjs.com/package/receptor) library to support their progressive enhancement javascript. Unfortunately the implementation does not really allow for extending their Javascript, or even simply adding support for new variants of components. Take the [Footer component](https://github.com/uswds/uswds/blob/3e6828fb786ad19347abaf0cb2bde04283171f93/src/js/components/footer.js#L7) for example. The code is hard-coded to use the `usa-footer--big` variant and is not configurable. For our footer we have defined our own variant (`usa-footer--nci-big`). Our current process is to define the class for the element as `<bem-block-name> <bem-modifier-name>` (e.g. `usa-footer usa-footer--nci-big`). Adding the `usa-footer--big` class would cause conflicts with our styles. Additionally the use of the receptor library approach is to add the "behaviors" to `document.body` and not find all elements. This makes it hard to interface with those elements wrapped by the behavior code. For example expanding all accordions on the page. This all has been discussed in the USWDS issues and discussions and will be looked into in the future. 

## Approach for Developing Components
Given the current state of USWDS Javascript and our current sprints it is evident that we must implement our own components. (Still using the USWDS syles and structures of course.) Components will be developed following the Guiding Principals below.

**Guiding Principals**
1. **We should be able to initialize components at any point in the page life-cycle.** This can occur on DOMContentLoaded, or after we have dynamically added a new component to the page.
2. **Initialization of components should be atomic.** The initialization of a component should work against a single element and not ALL elements on the page.
   * Providing additional methods to initialize multiple components based on a selector or array of elements does not conflict with this rule.
3. **Component state should be maintained separate from the HTML Element** In the old days of jQuery we used to dirty up the HTMLElement by just adding various functions or data points. This approach is dirty and leads to shortcuts in interacting with the "owning" code that added those elements. As such, component state should be maintained separate from the HTMLElement.
   * Component code CAN add additional child elements or manipulate other DOM properties (classes/styles/aria attributes) for the purpose of displaying controls of the component or accessibility.
4. **Each component should provide a static mechanism to access previously initialized instances of an element** There may be times where we have access to an HTMLElement that had previously be initialized. For example, a hash change event listener may need to find accordions on the page in order to expand a specific section. The listener should be able to find the HTMLElement in the DOM following standard mechanisms for finding elements. Then it should be able to pass this to a component's initialization code to get an instance of the Component without resetting the state. 
5. **Components will be defined as Classes** This should allow for others to inherit, and extend our components.
6. **Componeents should be designed for extendability** Components should be built to allow others to extend.
7. **Components should have proper and complete documentation** Given that others will most likely use these components, we should be able to generate documentation from our code.

### Component Classes

[[/Technical/JS/component-designs/diagrams/base-component.png|Component Class Diagram]]
