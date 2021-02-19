# Design System Repos, Packages and Publishing

[[/assets/diagrams/NCI_DS_Deped-Design System Repos.png|Design System Organization Diagram]]

## Repository: ncids
This is the main NCI Design System repository and contains the CSS, React Components and documentation web site. This is a monorepo using Lerna to manage the sub-packages. This is being setup as a Lerna monorepo in order to help with dependency management, easier issue tracking, allowing cross package updates in a single commit and easier versioning.

### ncids
This is the main CSS and VanillaJS repository. The npm package will be published to the NCIOCPL organization's GitHub registry. The storybook output will be published to a subdirectly under the designsystem.cancer.gov site. This repository depends on the USWDS package.

### ncids-react
This is the React component repository. The npm package will be published to the NCIOCPL organization's GitHub registry. The storybook output will be published to a subdirectly under the designsystem.cancer.gov site.

### docs
This is a Gatsby generated site containing the guidance, background, and technical information for the elements of the design system. Documentation should cover overall CSS, VanillaJS and React components. Documentation pages will be written in MDX (Markdown + JSX Components) format. The web site will be published to the future designsystem.cancer.gov.

## Repository: ncids-drupal-theme-base
This is a Drupal 8 base theme that uses the css/vanilla js package and provides common field templates and blocks. This is not contained in the monorepo. This will parallel the USWDS Drupal base theme in its setup. 