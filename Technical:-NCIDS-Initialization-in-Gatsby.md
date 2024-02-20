## Need
We have a number of NCIDS Components that use Javascript to progressively enhance those components. When displaying the components on the Documentation site we need to call the initialization scripts for those components. Under normal circumstances this would not be a problem. However, the introduction of Gatsby (v3) and React, bring a fair set of issues.

## Background
While Gatsby is a static site generator, it does not exactly generate a purely static web site. It is in essence a react app that uses SSR to generate HTML, which is rehydrated on load. So Gatsby/React will generate static HTML as long as none of the React components used are built with any hooks that delay elements being added to the DOM. (e.g., useEffect)  