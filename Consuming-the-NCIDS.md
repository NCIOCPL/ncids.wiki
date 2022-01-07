You need:
* sass-loader
  * with search paths
* postcss-loader
  * with autoprefixer & postcss-discard-comments
* css-loader
  * urls

The browserslist should be
```
"browserslist": {
  "production": [
    ">0.2%",
    "not dead",
    "not op_mini all"
  ],
  "development": [
    "last 1 chrome version",
    "last 1 firefox version",
    "last 1 safari version"
  ]
}

```
