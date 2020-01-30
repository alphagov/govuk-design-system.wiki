> This is a preview of a new pattern, for review by the Design System working group by 13 February 2020.


# Help users to recover from errors (validation)

Check the information users provide to make sure it’s valid. If there's an error in validation, tell the user what's gone wrong and how to fix it. Turn off HTML5 validation.
## When to use this pattern
Minimise the chances of the user making an error by:

- [making sure your questions are well designed](https://www.gov.uk/service-manual/design/designing-good-questions)
- accepting information in different formats as long as it’s not ambiguous (for example, you should accept postcodes with or without spaces)

But even if you design your questions well, users will sometimes provide information you can’t use. 

When this happens, use validation to let the user know that something has gone wrong.
## How it works
Validation should pick up:

- information that can’t be correct
- information that’s too ambiguous for you to use
- missing information that’s required

For example, if you’re asking for someone’s date of birth you shouldn’t accept ‘13’ in the month field.

### Telling the user about validation errors

If the user's answers fail validation:

- show them the page again, with the form fields as the user filled them in
- add ‘Error: ’ to the beginning of the `<title>` so screen readers read it out as soon as possible
- show an [error summary](https://design-system.service.gov.uk/components/error-summary/) at the top of a page
- move keyboard focus to the error summary
- show [error messages](https://design-system.service.gov.uk/components/error-message/) next to inputs with errors

Read guidance on [writing good error messages](https://design-system.service.gov.uk/components/error-message#be-clear-and-concise).

Unless your user research tells you there’s a good reason to do so, don’t show the error message:

- when users select or tab to a field
- as they are typing
- when they move away from a field

Only show the error messages when they click the ‘continue’ or ‘submit’ button at the bottom of the page.

## Client side and server side validation

Client side validation works in the browser, using either JavaScript or HTML. 

Do not add client-side validation unless you have found a clear need for it in your user research.

Even if you have client side validation, you must always validate a form on the server side as well. Because users can bypass client side validation, or it can just fail to work.

Make sure your server side and client side validation rules do not conflict.
## Do not use HTML5 validation

HTML5 validation is a type of client side validation built into browsers. Do not use it because the visual style, placement and content of the error messages cannot be made consistent with the GOV.UK Design System.

To avoid HTML5 validation:

- add `novalidate` to your form tags
- do not add `required` to your input fields
