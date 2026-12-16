
# Task 2: Colors, Typography and Styling Architecture

## Project
DevMeet 2026 - Developer Conference Event Page

## Objective
The objective of this task was to improve the visual appearance of the DevMeet event page using CSS colors, typography, design tokens and reusable component styles.

## Files Created and Updated

- `devmeet/css/tokens.css`
- `devmeet/css/base.css`
- `devmeet/css/components.css`
- `devmeet/index.html`
- `devmeet/register.html`

## 1. CSS Design Tokens

Created reusable CSS custom properties inside `tokens.css`.

The tokens include:
- Primary color
- Accent color
- Text color
- Background color
- Small, medium and large spacing
- Medium border radius

## 2. Color Formats

Used different CSS color formats:
- HEX: `#2563eb`
- RGB: `rgb(248, 250, 252)`
- HSL: `hsl(217, 91%, 60%)`
- Keyword: `white`

## 3. Typography

Used the Poppins Google Font for the event page.

Applied:
- Font family
- Font size
- Line height
- Letter spacing
- Font weight

Used relative units such as `rem` and `em` for scalable typography and spacing.

## 4. Hero Section

Added a hero section containing:
- Welcome heading
- Event description
- Registration button

## 5. Speaker Cards

Improved the speaker cards with:
- Background colors
- Rounded corners
- Borders
- Box shadows
- Circular speaker avatars

## 6. Schedule Section

Wrapped the event schedule table inside a scrolling container.

Used:
- `max-height`
- `overflow: auto`
- Table borders
- Background colors

## 7. Styling Architecture

Separated CSS into three files:

- `tokens.css` for reusable design variables.
- `base.css` for basic page styles and layout.
- `components.css` for visual styling and reusable components.

## Conclusion

Task 2 improved the DevMeet event page with a consistent color scheme, typography, reusable CSS variables, styled speaker cards, a hero section and a scrollable event schedule.
