<details>
<summary><h2>General Color Changes</h2></summary>

| Token                  | Change                           | Visualization                                                     | Value Change         |
| :--------------------- | :------------------------------- | :---------------------------------------------------------------- | :------------------- |
| `'primary'`            | `'cerulean-50' to 'cerulean-60'` | <ColorChip color={"#007bbd"} /> - <ColorChip color={"#006297"} /> | #007bbd to #006297 |
| `'primary-dark'`       | `'cerulean-60' to 'cerulean-70'` | <ColorChip color={"#006297"} /> - <ColorChip color={"#004971"} /> | `#006297 to #004971` |
| `'primary-darker'`     | `'cerulean-70' to 'cerulean-80'` | <ColorChip color={"#004971"} /> - <ColorChip color={"#00314B"} /> | `#004971 to #00314B` |
| `'accent-cool-dark'`   | `'navy-60' to 'navy-70'`         | <ColorChip color={"#3e6498"} /> - <ColorChip color={"#284976"} /> | `#3e6498 to #284976` |
| `'accent-cool-darker'` | `'navy-70' to 'navy-90'`         | <ColorChip color={"#284976"} /> - <ColorChip color={"#06162D"} /> | `#284976 to #06162D` |
| `'secondary-dark'`     | `'teal-60' to 'teal-70'`         | <ColorChip color={"#226467"} /> - <ColorChip color={"#1E4C4F"} /> | `#004971 to #00314B` |
| `'secondary-darker'`   | `'teal-70' to 'teal-80'`         | <ColorChip color={"#1E4C4F"} /> - <ColorChip color={"#17373A"} /> | `#004971 to #00314B` |

| background-color |  |
| USWDS Defaults | NCIDS Changes |
| :--- | :---  |
| .bg-transparent: transparent | |
| .bg-black: black | |
| .bg-white: white | |
| .bg-red: get-system-color("red", 50, "vivid") | |
| .bg-orange: get-system-color("orange", 40, "vivid") | |
| .bg-gold: get-system-color("gold", 20, "vivid") | |
| .bg-yellow: get-system-color("yellow", 10, "vivid") | |
| .bg-green: get-system-color("green", 50, "vivid") | |
| .bg-mint: get-system-color("mint", 30, "vivid") | |
| .bg-cyan: get-system-color("cyan", 40, "vivid") | |
| .bg-blue: get-system-color("blue", 50, "vivid") | |
| .bg-indigo: get-system-color("indigo", 50) | |
| .bg-violet: get-system-color("violet", 50) | |
| .bg-magenta: get-system-color("magenta", 50, "vivid") | |
| .bg-gray-5:  | |
| .bg-gray-10:  | |
| .bg-gray-30:  | |
| .bg-gray-50:  | |
| .bg-gray-70:  | |
| .bg-gray-90:  | |
| .bg-base-lightest:  | |
| .bg-base-lighter:  | |
| .bg-base-light:  | |
| .bg-base:  | |
| .bg-base-dark:  | |
| .bg-base-darker:  | |
| .bg-base-darkest:  | |
| .bg-ink:  | |
| .bg-primary-lightest:  | |
| .bg-primary-lighter:  | |
| .bg-primary-light:  | |
| .bg-primary:  | |
| .bg-primary-vivid:  | |
| .bg-primary-dark:  | |
| .bg-primary-darker:  | |
| .bg-primary-darkest:  | |
| .bg-secondary-lightest:  | |
| .bg-secondary-lighter:  | |
| .bg-secondary-light:  | |
| .bg-secondary:  | |
| .bg-secondary-vivid:  | |
| .bg-secondary-dark:  | |
| .bg-secondary-darker:  | |
| .bg-secondary-darkest:  | |
| .bg-accent-warm-darkest:  | |
| .bg-accent-warm-darker:  | |
| .bg-accent-warm-dark:  | |
| .bg-accent-warm:  | |
| .bg-accent-warm-light:  | |
| .bg-accent-warm-lighter:  | |
| .bg-accent-warm-lightest:  | |
| .bg-accent-cool-darkest:  | |
| .bg-accent-cool-darker:  | |
| .bg-accent-cool:  | |
| .bg-accent-cool-light:  | |
| .bg-accent-cool-lighter:  | |
| .bg-accent-cool-lightest:  | |
| .bg-:  | |
| .bg-:  | |
| .bg-:  | |
| .bg-:  | |
| .bg-:  | |
| .bg-:  | |
| .bg-:  | |
| .bg-:  | |
| .bg-:  | |
| .bg-:  | |
| .bg-:  | |
| .bg-:  | |
| .bg-:  | |
| .bg-:  | |
| .bg-:  | |
| .bg-:  | |
| .bg-:  | |
| .bg-:  | |
| .bg-:  | |
| .bg-:  | |
| .bg-:  | |
| .bg-:  | |

<details>
<summary>Developer Junk</summary>

```scss
$standard-colors: map-collect(
  $tokens-color-theme,
  $tokens-color-state,
  $tokens-color-global
);

$extended-colors: map-collect($system-colors, $tokens-color-basic);

/// all of these

$tokens-color-theme: (
  "base-lightest": set-theme-color(settings.$theme-color-base-lightest, no-warn),
  "base-lighter": set-theme-color(settings.$theme-color-base-lighter, no-warn),
  "base-light": set-theme-color(settings.$theme-color-base-light, no-warn),
  "base": set-theme-color(settings.$theme-color-base, no-warn),
  "base-dark": set-theme-color(settings.$theme-color-base-dark, no-warn),
  "base-darker": set-theme-color(settings.$theme-color-base-darker, no-warn),
  "base-darkest": set-theme-color(settings.$theme-color-base-darkest, no-warn),
  "ink": set-theme-color(settings.$theme-color-base-ink, no-warn),
  "primary-lightest":
    set-theme-color(settings.$theme-color-primary-lightest, no-warn),
  "primary-lighter":
    set-theme-color(settings.$theme-color-primary-lighter, no-warn),
  "primary-light": set-theme-color(settings.$theme-color-primary-light, no-warn),
  "primary": set-theme-color(settings.$theme-color-primary, no-warn),
  "primary-vivid": set-theme-color(settings.$theme-color-primary-vivid, no-warn),
  "primary-dark": set-theme-color(settings.$theme-color-primary-dark, no-warn),
  "primary-darker":
    set-theme-color(settings.$theme-color-primary-darker, no-warn),
  "primary-darkest":
    set-theme-color(settings.$theme-color-primary-darkest, no-warn),
  "secondary-lightest":
    set-theme-color(settings.$theme-color-secondary-lightest, no-warn),
  "secondary-lighter":
    set-theme-color(settings.$theme-color-secondary-lighter, no-warn),
  "secondary-light":
    set-theme-color(settings.$theme-color-secondary-light, no-warn),
  "secondary": set-theme-color(settings.$theme-color-secondary, no-warn),
  "secondary-vivid":
    set-theme-color(settings.$theme-color-secondary-vivid, no-warn),
  "secondary-dark":
    set-theme-color(settings.$theme-color-secondary-dark, no-warn),
  "secondary-darker":
    set-theme-color(settings.$theme-color-secondary-darker, no-warn),
  "secondary-darkest":
    set-theme-color(settings.$theme-color-secondary-darkest, no-warn),
  "accent-warm-darkest":
    set-theme-color(settings.$theme-color-accent-warm-darkest, no-warn),
  "accent-warm-darker":
    set-theme-color(settings.$theme-color-accent-warm-darker, no-warn),
  "accent-warm-dark":
    set-theme-color(settings.$theme-color-accent-warm-dark, no-warn),
  "accent-warm": set-theme-color(settings.$theme-color-accent-warm, no-warn),
  "accent-warm-light":
    set-theme-color(settings.$theme-color-accent-warm-light, no-warn),
  "accent-warm-lighter":
    set-theme-color(settings.$theme-color-accent-warm-lighter, no-warn),
  "accent-warm-lightest":
    set-theme-color(settings.$theme-color-accent-warm-lightest, no-warn),
  "accent-cool-darkest":
    set-theme-color(settings.$theme-color-accent-cool-darkest, no-warn),
  "accent-cool-darker":
    set-theme-color(settings.$theme-color-accent-cool-darker, no-warn),
  "accent-cool-dark":
    set-theme-color(settings.$theme-color-accent-cool-dark, no-warn),
  "accent-cool": set-theme-color(settings.$theme-color-accent-cool, no-warn),
  "accent-cool-light":
    set-theme-color(settings.$theme-color-accent-cool-light, no-warn),
  "accent-cool-lighter":
    set-theme-color(settings.$theme-color-accent-cool-lighter, no-warn),
  "accent-cool-lightest":
    set-theme-color(settings.$theme-color-accent-cool-lightest, no-warn),
);


/// all of these

$tokens-color-state: (
  "error-lighter": set-theme-color(settings.$theme-color-error-lighter, no-warn),
  "error-light": set-theme-color(settings.$theme-color-error-light, no-warn),
  "error": set-theme-color(settings.$theme-color-error, no-warn),
  "error-dark": set-theme-color(settings.$theme-color-error-dark, no-warn),
  "error-darker": set-theme-color(settings.$theme-color-error-darker, no-warn),
  "warning-lighter":
    set-theme-color(settings.$theme-color-warning-lighter, no-warn),
  "warning-light": set-theme-color(settings.$theme-color-warning-light, no-warn),
  "warning": set-theme-color(settings.$theme-color-warning, no-warn),
  "warning-dark": set-theme-color(settings.$theme-color-warning-dark, no-warn),
  "warning-darker":
    set-theme-color(settings.$theme-color-warning-darker, no-warn),
  "success-lighter":
    set-theme-color(settings.$theme-color-success-lighter, no-warn),
  "success-light": set-theme-color(settings.$theme-color-success-light, no-warn),
  "success": set-theme-color(settings.$theme-color-success, no-warn),
  "success-dark": set-theme-color(settings.$theme-color-success-dark, no-warn),
  "success-darker":
    set-theme-color(settings.$theme-color-success-darker, no-warn),
  "info-lighter": set-theme-color(settings.$theme-color-info-lighter, no-warn),
  "info-light": set-theme-color(settings.$theme-color-info-light, no-warn),
  "info": set-theme-color(settings.$theme-color-info, no-warn),
  "info-dark": set-theme-color(settings.$theme-color-info-dark, no-warn),
  "info-darker": set-theme-color(settings.$theme-color-info-darker, no-warn),
  "disabled-light":
    set-theme-color(settings.$theme-color-disabled-light, no-warn),
  "disabled": set-theme-color(settings.$theme-color-disabled, no-warn),
  "disabled-dark": set-theme-color(settings.$theme-color-disabled-dark, no-warn),
  "emergency": set-theme-color(settings.$theme-color-emergency, no-warn),
  "emergency-dark":
    set-theme-color(settings.$theme-color-emergency-dark, no-warn),
);


///

$tokens-color-global: (
  "transparent": transparent,
  "black": black,
  "white": white,
);

/// these don't get generated because........

            // If $val-value == null, or if $val-value is a map and
            // the content key or the dependency key has a null value
            // set $val-value to `false`...

$system-colors: general.map-collect(
  $system-color-red-cool,
  $system-color-red,
  $system-color-red-warm,
  $system-color-orange-warm,
  $system-color-orange,
  $system-color-gold,
  $system-color-yellow,
  $system-color-green-warm,
  $system-color-green,
  $system-color-green-cool,
  $system-color-mint,
  $system-color-mint-cool,
  $system-color-cyan,
  $system-color-blue-cool,
  $system-color-blue,
  $system-color-blue-warm,
  $system-color-indigo-cool,
  $system-color-indigo,
  $system-color-indigo-warm,
  $system-color-violet,
  $system-color-violet-warm,
  $system-color-magenta,
  $system-color-gray-cool,
  $system-color-gray,
  $system-color-gray-warm,
  $system-color-black-transparent,
  $system-color-white-transparent
);

/// these if true

$tokens-color-basic: (
  "red": get-system-color("red", 50, "vivid"),
  "red-warm": false,
  "orange-warm": false,
  "orange": get-system-color("orange", 40, "vivid"),
  "gold": get-system-color("gold", 20, "vivid"),
  "yellow": get-system-color("yellow", 10, "vivid"),
  "green-warm": false,
  "green": get-system-color("green", 50, "vivid"),
  "green-cool": false,
  "mint": get-system-color("mint", 30, "vivid"),
  "mint-cool": false,
  "cyan": get-system-color("cyan", 40, "vivid"),
  "blue": get-system-color("blue", 50, "vivid"),
  "blue-warm": false,
  "indigo-cool": false,
  "indigo": get-system-color("indigo", 50),
  "indigo-warm": false,
  "violet": get-system-color("violet", 50),
  "violet-warm": false,
  "magenta": get-system-color("magenta", 50, "vivid"),
  "gray-cool": false,
  "gray": false,
  "gray-warm": false,
  "black-transparent": false,
  "white-transparent": false,
);

```
</details>
</details>

<details>
<summary><h2>More Specific Color Changes</h2></summary>

| Token                            | Change                              | Visualization                                                     | Value Change         |
| :------------------------------- | :---------------------------------- | :---------------------------------------------------------------- | :------------------- |
| `'$theme-color-error-family'`    | `'red-warm' to 'cranberry'`         |                                                                   |                      |
| `'$theme-color-error-light'`     | `'cranberry-40' to 'cranberry-30v'` | <ColorChip color={"#d66e8a"} /> - <ColorChip color={"#f27da2"} /> | `#d66e8a to #f27da2` |
| `'$theme-color-error-lighter'`   | `'cranberry-20' to 'cranberry-10v'` | <ColorChip color={"#f1c5d2"} /> - <ColorChip color={"#ffdbe7"} /> | `#f1c5d2 to #ffdbe7` |
| `'$theme-color-error'`           | `'cranberry-60' to 'cranberry-50v'` | <ColorChip color={"#bb0e3d"} /> - <ColorChip color={"#e41154"} /> | `#bb0e3d to #e41154` |
| `'$theme-color-error-dark'`      | `'red-60v' to 'cranberry-60v'`      | <ColorChip color={"#b50909"} /> - <ColorChip color={"#b60d43"} /> | `#b50909 to #b60d43` |
| `'$theme-color-error-darker'`    | `'red-70' to 'cranberry-70'`        | <ColorChip color={"#6f3331"} /> - <ColorChip color={"#950b30"} /> | `#6f3331 to #950b30` |
| `'$theme-color-warning-family'`  | `'gold' to 'golden'`                |                                                                   |                      |
| `'$theme-color-warning-light'`   | `'golden-10' to 'golden-10v'`       | <ColorChip color={"#fee685"} /> - <ColorChip color={"#ffe396"} /> | `#fee685 to #ffe396` |
| `'$theme-color-warning-lighter'` | `'yellow-5' to 'golden-5'`          | <ColorChip color={"#faf3d1"} /> - <ColorChip color={"#fdf2bf"} /> | `#faf3d1 to #fdf2bf` |
| `'$theme-color-warning'`         | `'golden-20' to 'golden-20v'`       | <ColorChip color={"#face00"} /> - <ColorChip color={"#ffbe2e"} /> | `#face00 to #ffbe2e` |
| `'$theme-color-warning-dark'`    | `'golden-30' to 'golden-30v'`       | <ColorChip color={"#ddaa01"} /> - <ColorChip color={"#e5a000"} /> | `#ddaa01 to #e5a000` |
| `'$theme-color-warning-darker'`  | `'gold-50v' to 'golden-50v'`        | <ColorChip color={"#936f38"} /> - <ColorChip color={"#936f38"} /> | `#936f38 to #936f38` |
| `'$theme-color-success-family'`  | `'green-cool' to 'teal'`            |                                                                   |                      |
| `'$theme-color-success-light'`   | `'teal-20' to 'teal-20v'`           | <ColorChip color={"#93d8dc"} /> - <ColorChip color={"#67e4e8"} /> | `#93d8dc to #67e4e8` |
| `'$theme-color-success-lighter'` | `'green-cool-5' to 'teal-5'`        | <ColorChip color={"#ecf3ec"} /> - <ColorChip color={"#dbf2f3"} /> | `#ecf3ec to #dbf2f3` |
| `'$theme-color-success'`         | `'teal-40' to 'teal-40v'`           | <ColorChip color={"#3c989e"} /> - <ColorChip color={"#42979a"} /> | `#3c989e to #42979a` |
| `'$theme-color-success-dark'`    | `'teal-50' to 'teal-50v'`           | <ColorChip color={"#298085"} /> - <ColorChip color={"#338084"} /> | `#298085 to #338084` |
| `'$theme-color-success-darker'`  | `'green-cool-60v' to 'teal-60v'`    | <ColorChip color={"#216e1f"} /> - <ColorChip color={"#206b6f"} /> | `#216e1f to #206b6f` |
| `'$theme-color-info-family'`     | `'cyan' to 'cerulean'`              |                                                                   |                      |
| `'$theme-color-info-light'`      | `'cerulean-30' to 'cerulean-20'`    | <ColorChip color={"#66afd7"} /> - <ColorChip color={"#99cae4"} /> | `#66afd7 to #99cae4` |
| `'$theme-color-info-lighter'`    | `'cyan-5' to 'cerulean-10'`         | <ColorChip color={"#e7f6f8"} /> - <ColorChip color={"#d4e7f2"} /> | `#e7f6f8 to #d4e7f2` |
| `'$theme-color-info'`            | `'cerulean-50' to 'cerulean-30v'`   | <ColorChip color={"#007bbd"} /> - <ColorChip color={"#51b8f0"} /> | `#007bbd to #51b8f0` |
| `'$theme-color-info-dark'`       | `'cyan-40v' to 'cerulean-40v'`      | <ColorChip color={"#009ec1"} /> - <ColorChip color={"#2099df"} /> | `#009ec1 to #2099df` |
| `'$theme-color-info-darker'`     | `'blue-cool-60' to 'cerulean-60v'`  | <ColorChip color={"#2e6276"} /> - <ColorChip color={"#01679d"} /> | `#2e6276 to #01679d` |
| `'$theme-color-emergency'`       | `'red-warm-60v' to 'cranberry-60v'` | <ColorChip color={"#9c3d10"} /> - <ColorChip color={"#b60d43"} /> | `#9c3d10 to #b60d43` |
| `'$theme-color-emergency-dark'`  | `'red-warm-80' to 'cranberry-80'`   | <ColorChip color={"#332d29"} /> - <ColorChip color={"#700824"} /> | `#332d29 to #700824` |
| `'$theme-link-color'`            | `'primary' to 'cerulean-60v'`       | <ColorChip color={"#007bbd"} /> - <ColorChip color={"#01679d"} /> | `#007bbd to #01679d` |
</details>

<details>
<summary><h2>Shadow Changes</h2></summary>

| Shadow Token    | CSS Values (Old to New)                                                                               | Visualization                                                                                                                |
| :-------------- | :---------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------- |
| `'shadow-none'` | `'none'`                                                                                              | <div style="box-shadow: none">Shadow None (No Change)</div>                                                                  |
| `'shadow-1'`    | `'box-shadow: 0 1px 4px 0 rgba(0, 0, 0, 0.1)'`<br/>`'box-shadow: 0 1px 4px 0 rgba(0, 0, 0, 0.3)'`     | <div style="box-shadow: 0 1px 4px 0 rgba(0, 0, 0, 0.1)">Old Shadow 1</div><br/><div className="shadow-1">New Shadow 1</div>  |
| `'shadow-2'`    | `'box-shadow: 0 4px 8px 0 rgba(0, 0, 0, 0.1)'`<br/>`'box-shadow: 0 4px 8px 0 rgba(0, 0, 0, 0.3)'`     | <div style="box-shadow: 0 4px 8px 0 rgba(0, 0, 0, 0.1)">Old Shadow 2</div><br/><div className="shadow-2">New Shadow 2</div>  |
| `'shadow-3'`    | `'box-shadow: 0 8px 16px 0 rgba(0, 0, 0, 0.1)'`<br/>`'box-shadow: 0 8px 16px 0 rgba(0, 0, 0, 0.3)'`   | <div style="box-shadow: 0 1px 16px 0 rgba(0, 0, 0, 0.1)">Old Shadow 3</div><br/><div className="shadow-3">New Shadow 3</div> |
| `'shadow-4'`    | `'box-shadow: 0 12px 24px 0 rgba(0, 0, 0, 0.1)'`<br/>`'box-shadow: 0 12px 24px 0 rgba(0, 0, 0, 0.3)'` | <div style="box-shadow: 0 1px 24px 0 rgba(0, 0, 0, 0.1)">Old Shadow 4</div><br/><div className="shadow-4">New Shadow 4</div> |
| `'shadow-5'`    | `'box-shadow: 0 16px 32px 0 rgba(0, 0, 0, 0.1)'`<br/>`'box-shadow: 0 16px 32px 0 rgba(0, 0, 0, 0.3)'` | <div style="box-shadow: 0 1px 32px 0 rgba(0, 0, 0, 0.1)">Old Shadow 5</div><br/><div className="shadow-5">New Shadow 5</div> |

| USWDS Defaults | NCIDS Changes |
| :--- | :--- |
| `.box-shadow-none: none` | |
| `.box-shadow-1: 0 units(1px) units(0.5) 0 rgba(0, 0, 0, 0.1)` | `.box-shadow-1: 0 units(1px) units(0.5) 0 rgba(0, 0, 0, 0.3)` |
| `.box-shadow-2: 0 units(0.5) units(1) 0 rgba(0, 0, 0, 0.1)` | `.box-shadow-2: 0 units(0.5) units(1) 0 rgba(0, 0, 0, 0.3)` |
| `.box-shadow-3: 0 units(1) units(2) 0 rgba(0, 0, 0, 0.1)` | `.box-shadow-3: 0 units(1) units(2) 0 rgba(0, 0, 0, 0.3)` |
| `.box-shadow-4: 0 units(1.5) units(3) 0 rgba(0, 0, 0, 0.1)` | `.box-shadow-4: 0 units(1.5) units(3) 0 rgba(0, 0, 0, 0.3)` |
| `.box-shadow-5: 0 units(2) units(4) 0 rgba(0, 0, 0, 0.1)` | `.box-shadow-5: 0 units(2) units(4) 0 rgba(0, 0, 0, 0.3)` |

<details>
  <summary>Developer junk</summary>

```scss
/*
========================================
box-shadow
----------------------------------------
usage:
  .box-shadow-[value]
----------------------------------------
output:
  box-shadow: [value];
----------------------------------------
example:
  .box-shadow-1 {
    box-shadow: 0 1px 2px 0 rgba(0,0,0,0.10); }
----------------------------------------
*/


$u-box-shadow: (
  box-shadow: (
    base: "shadow",
    modifiers: null,
    values:
      map-collect(get-palettes($box-shadow-palettes), $box-shadow-manual-values),
    settings: $box-shadow-settings,
    property: "box-shadow",
    type: "utility",
  ),
);

///
 
$box-shadow-palettes: ("palette-box-shadow-default") !default;

$box-shadow-manual-values: () !default;

///

"palette-box-shadow-default": get-standard-values(box-shadow),

///

  box-shadow: (
    standard: (
      "none": none,
      1: 0 units(1px) units(0.5) 0 rgba(0, 0, 0, 0.1),
      2: 0 units(0.5) units(1) 0 rgba(0, 0, 0, 0.1),
      3: 0 units(1) units(2) 0 rgba(0, 0, 0, 0.1),
      4: 0 units(1.5) units(3) 0 rgba(0, 0, 0, 0.1),
      5: 0 units(2) units(4) 0 rgba(0, 0, 0, 0.1),
    ),
    extended: (),

///

@mixin u-shadow($value...) {
  $value: unpack($value);
  $important: null;
  @if has-important($value) {
    $value: remove($value, "!important");
    @if list.length($value) == 1 {
      $value: de-list($value);
    }
    $important: " !important";
  }
  box-shadow: get-uswds-value("box-shadow", $value...) #{$important};
}

///

$box-shadow-settings: (
  output: true,
  responsive: false,
  active: false,
  focus: false,
  hover: true,
  visited: false,
) !default;



```
</details>
</details>

<details>
<summary><h2>Font Changes</h2></summary>

| Token                           | Change             | Value Change                               |
| :------------------------------ | :----------------- | :----------------------------------------- |
| `'$theme-type-scale-xs'`        | `'4' to '5'`       | `~15px to ~16px`                           |
| `'$theme-type-scale-sm'`        | `'5' to '7'`       | `~16px to ~18px`                           |
| `'$theme-type-scale-md'`        | `'6' to '8'`       | `~17px to ~20px`                           |
| `'$theme-type-scale-xl'`        | `'12' to '10'`     | `~32px to ~24px`                           |
| `'$theme-type-scale-2xl'`       | `'14' to '11'`     | `~40px to ~28px`                           |
| `'$theme-type-scale-3xl'`       | `'15' to '12'`     | `~48px to ~32px`                           |
| `'$theme-font-weight-semibold'` | `'600' to 'false'` | `Disables semibold`                        |
| `'$theme-font-weight-bold'`     | `'700' to '600'`   | `Bold font-weight changes from 700 to 600` |
</details>
