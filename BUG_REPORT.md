# BUG_REPORT.md

## Bug #1 – Empty submissions are allowed

### Root Cause
The `validate()` function always returns `true` instead of returning an `errors` object. Because of this, invalid form data passes validation and `handleSubmit()` continues to call the API even when required fields are empty.

---

## Bug #2 – Submit button does not disable during submission

### Root Cause
`setLoading(true)` is not triggered before the async API call, and the submit button is not correctly connected to the `loading` state using `disabled={loading}`. This allows users to click the submit button multiple times, causing duplicate submissions.

---

## Bug #3 – Form does not reset after successful submission

### Root Cause
The form state is not reset after a successful API response because `setForm(EMPTY_FORM)` is missing from the success path inside the `try` block. As a result, previously entered values remain in the input fields.

---

## Bug #4 – Server errors are swallowed silently

### Root Cause
The `catch` block does not handle or display the caught error. When the API throws an error (such as a 409 conflict when the title contains "login"), the error is silently ignored and no feedback is shown to the user.

---

## Bug #5 – Field-level validation messages are not displayed

### Root Cause
Although validation errors may be generated, the `errors` state is not wired to the JSX. Input fields do not conditionally render error messages or visual indicators like red borders, so users cannot see which fields are invalid.

---

## Bug #6 – Negative step count is accepted

### Root Cause
The `validate()` function does not check whether `stepsCount` is less than zero. Since no validation rule exists for negative values, invalid step counts are submitted successfully.


## Deployed link

https://fix-the-broken-form-track-flow.vercel.app/