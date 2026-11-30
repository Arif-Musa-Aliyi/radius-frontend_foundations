# Task 4 Documentation

## Validation Test Results

| Field               | Input Used     | Expected Result                                            | Actual Result              |
| ------------------- | -------------- | ---------------------------------------------------------- | -------------------------- |
| Full Name           | Empty          | Browser blocks submission because field is required        | Browser blocked submission |
| Full Name           | Ab             | Browser rejects input because it is shorter than minlength | Browser blocked submission |
| Email               | abdi.gmail.com | Browser rejects invalid email format                       | Browser blocked submission |
| Username            | abdi@123       | Browser rejects pattern mismatch                           | Browser blocked submission |
| Years of Experience | 100            | Browser rejects value above maximum (40)                   | Browser blocked submission |
| Date of Birth       | 1980-01-01     | Browser rejects date outside allowed range                 | Browser blocked submission |
| Password            | 12345          | Browser rejects password shorter than minlength            | Browser blocked submission |
| Terms Agreement     | Unchecked      | Browser blocks submission because agreement is required    | Browser blocked submission |

---

## Difference Between GET and POST

### GET

GET appends form data to the URL as a query string.

Example:

```
/search?search=html
```

The submitted data is visible in the browser's address bar and can be bookmarked or shared.

### POST

POST sends data in the request body.

Example:

```html
<form action="/submit" method="post"></form>
```

The submitted data does not appear in the URL and is commonly used for registration and data collection forms.

---

## Difference Between Submit, Reset, and Button Types

### Submit Button

```html
<button type="submit">Register</button>
```

Submits the form to the specified action.

### Reset Button

```html
<button type="reset">Reset Form</button>
```

Restores all form controls to their default values.

### Button Type

```html
<button type="button">Click Me</button>
```

Has no built-in behavior and normally requires JavaScript to perform an action.

---

## Why Browser Validation Alone Is Not Enough

Browser validation improves user experience by preventing many invalid submissions before they reach the server. However, it is not sufficient for security because users can disable browser validation, modify requests, or send data directly to the server.

Server-side validation is still required to:

- Verify all submitted data.
- Prevent malicious input.
- Protect databases and applications.
- Enforce business rules consistently.

Therefore, browser validation should be used together with server-side validation, not as a replacement for it.
