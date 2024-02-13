# Form structure

```html
<form class="usa-form">
  <div class="usa-fieldset">
    <div class="usa-legend usa-legend--large">
      A simple form
    </div>

    <div class="usa-form-group">
      <label class="usa-label" for="input-type-text">Text input label</label>
      <input class="usa-input" name="input-type-text" />
    </div>

    <div class="usa-form-group">
      <label class="usa-label" for="input-type-textarea">Text area label</label>
      <textarea class="usa-textarea" name="input-type-textarea"></textarea>
    </div>
  </div>

  <button class="usa-button" type="submit">Submit</button>
</form>
```

* Form
  * Fieldset
    * Legend
    * Form group
      * Label
      * Form control
    * Submit button

# Form elements

## Form

|           | Form              |
|-----------|-------------------|
| Element   | `<form>`          |
| Class     | `usa-form`        |
| Modifiers | `usa-form--large` |

* MDN the form element: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form
* USWDS on the form component: https://designsystem.digital.gov/components/form/

### Storybook

* Forms
  * Form elements
    * Form
      * Default
        * Default state
        * Error state
        * Disabled state
      * Variants
      * Modifiers
        * Large form
      * Test cases
  * Form controls

## Fieldset

|           | Fieldset          |
|-----------|-------------------|
| Element   | `<fieldset>`      |
| Class     | `usa-fieldset`    |
| Modifiers |                   |

* MDN the fieldset element: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/fieldset
* USWDS on the fieldset component: undocumented component

## Legend

|           | Legend            |
|-----------|-------------------|
| Element   | `<legend>`          |
| Class     | `usa-legend`        |
| Modifiers | `usa-legend--large` |

* MDN the legend element: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/legend
* USWDS on the legend component: undocumented component

## Form group

|           | Form group        |
|-----------|-------------------|
| Element   |                   |
| Class     | `usa-form-grop`   |
| Modifiers | `usa-form-group--error` |

* Not an HTML element
* USWDS on the from group component: undocumented component

## Label

|           | Label             |
|-----------|-------------------|
| Element   | `<label>`          |
| Class     | `usa-label`        |
| Modifiers | `usa-label--large` |

* MDN the label element: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/label
* USWDS on the label component: undocumented component

## Hint

|           | Hint              |
|-----------|-------------------|
| Element   |                      |
| Class     | `usa-hint`           |
| Modifiers | `usa-hint--required` |

* Not an HTML element
* USWDS on the hint component: undocumented component

## Error message

|           | Error message     |
|-----------|-------------------|
| Element   |                                  |
| Class     | `usa-error-message`              |
| Modifiers | `usa-error-message--nci-inverse` |

* Not an HTML element
* USWDS on the error message component: undocumented component

## Password

|           | Password          |
|-----------|-------------------|
| Element   |                     |
| Class     | `usa-show-password` |
| Modifiers |  |

* Not an HTML element
* USWDS on the password component: undocumented component

Note: This is found in `_usa-password` but also in `usa-form`

## Form buttons

Form buttons are not components but are an important part of forms.

They may be used as input or button elements as long as the attribute `type="submit"` is correctly applied.

* MDN on the button element: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/button
* USWDS on the button component: https://designsystem.digital.gov/components/button/

### Submit

```html
<input class="usa-button" type="submit" value="Submit" />
```

```html
<button class="usa-button" type="submit">Submit</button>
```

* MDN on submit input: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/submit
* USWDS on submit button: undocumented

### Reset

```html
<input class="usa-button" type="reset" value="Reset" />
```

```html
<button class="usa-button" type="reset">Reset</button>
```

* MDN on reset input: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/reset
* USWDS on reset button: undocumented

# Form controls

## Input

## Textarea

## ..

# Form templates

## ...


