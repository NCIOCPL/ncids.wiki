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

### Guidance

#### Accessibility guidance
  * **Don’t control element order with CSS.** Display form controls in the same order in the HTML as they appear on screen. Don’t use CSS to rearrange the form controls. Screen readers narrate form elements in the order they appear in the HTML.
  * **Align validation with form controls.** Visually align validation messages with the form controls so people using screen magnifiers can read them quickly.
  * **Use simple vertical layouts.** Keep your form blocks in a vertical pattern. This approach is ideal, from an accessibility standpoint, because of limited vision that makes it hard to scan from right to left.

#### Identifying required fields

* **Show whether a field is required or optional.** Mark required fields as required by using a red asterisk (*).
Use text descriptions. Combine red asterisks (*) with a text description at the top of the form instructing the user of its meaning.
* **Example:** “A red asterisk (*) indicates a required field.”
* **Use the required attribute.** Add the required attribute to your form elements to indicate that a field must be filled out before submitting the form.
* **Mark optional fields as "optional."** Label optional fields with the word “optional” placed in parentheses.
Example: (optional)
* **Let users know if there is an error.** Use a message or [alert](https://designsystem.digital.gov/components/alert) to notify the user if a field that is required was not completed, and indicate which field was not completed. Additionally, include an error notification in the page title (title element) for screen readers.
* **Note:** One-field forms are the exception and do not need to be marked with a required label or symbol.

### Storybook

* Forms
  * Form elements
    * Form
      * Default
        * **Default state**
      * Variants
      * Modifiers
        * **Large form**
      * Test cases
  * Form controls

> [!NOTE]
> Form and large form do not have stories to copy from USWDS's storybook. We may consider testing the large modifier with form pattern stories.

## Fieldset

|           | Fieldset          |
|-----------|-------------------|
| Element   | `<fieldset>`      |
| Class     | `usa-fieldset`    |
| Modifiers |                   |

* MDN the fieldset element: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/fieldset
* USWDS on the fieldset component: undocumented component


### Guidance

#### Accessibility guidance
  * **Use proper markup.** Group each set of thematically related controls in a fieldset element. Use the legend element to offer a label within each one. The fieldset and legend elements make it easier for those who use screen readers to navigate the form.
  * **Use legends.** Use a single legend for fieldset (this is required). One common use of the fieldset and legend elements is a question with radio-button options for answers. The question text and radio buttons are wrapped in a fieldset, with the question itself being inside the legend tag.
  * **Embed multiple fieldsets and legends for more complex forms.**

## Legend

|           | Legend            |
|-----------|-------------------|
| Element   | `<legend>`          |
| Class     | `usa-legend`        |
| Modifiers | `usa-legend--large` |

* MDN the legend element: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/legend
* USWDS on the legend component: undocumented component

### Guidance

#### Accessibility guidance

* **Use proper markup.** Group each set of thematically related controls in a fieldset element. Use the legend element to offer a label within each one. The fieldset and legend elements make it easier for those who use screen readers to navigate the form.
* **Use legends.** Use a single legend for fieldset (this is required). One common use of the fieldset and legend elements is a question with radio-button options for answers. The question text and radio buttons are wrapped in a fieldset, with the question itself being inside the legend tag.
* **Embed multiple fieldsets and legends for more complex forms.**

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

### Storybook

* Forms
  * Form elements
      * Test cases
  * Form controls
    * Form
      * Default
        * Default state
        * Error state
        * Disabled state
      * Variants
      * Modifiers

## Textarea

## ..

# Form templates

## ...


