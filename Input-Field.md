# Functions defintion

## `createInputField(x, y, type?, placeholder?, style)`

Create and display an input field.

**Arguments:**
- `x` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The left position of the field in pixels.
- `y` *[number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)* The top position of the field in pixels.
- `type` *[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)* The type attribute of the field (default is `text`).
- `placeholder` *[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)* The place holder text (default is empty).
- `style` *[string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)* The CSS Styles properties.

**Return:** *[InputField](#InputField)*

---
## `destroyInputField(inputField)`

Destroy the field.

**DON'T FORGET TO USE THIS FUNCTION FOR EACH INPUT CREATED!**

**Arguments:**
- `inputFields` *[InputField](#InputField)* The field to be destroyed.

**Return:** *Void*

---
# Types definition

## InputField

```typescript
{
  position: { x: number; y: number };
  type: string;
  placeholder: string;
  style: CSSStyleDeclaration;
  input: HTMLInputElement;
  width: number;
  height: number;
  fontSize: string;
  submitted: boolean;
  _oldSubmitted: boolean;
  value: string;
}
```
- `position` is the left and top position of the field.
- `type` is the type CSS attribute of the field.
- `placeholder` is the placeholder field.
- `style` is the CSS Style properties of the field.
- `input` is the input field DOM element.
- `witdh` is the width size of the field.
- `height` is the height size of the field.
- `fontSize` is the font size in the field.
- `submitted` is a flag `true` if the field is submitted.
- `_oldSubmitted` is a private property. *Do not use it!*
- `value` is the value of the field.