
# Task 3: Positioning and Interactive States

## Project
DevMeet 2026 - Developer Conference Event Page

## Objective
The objective of this task was to improve the DevMeet event page using CSS positioning, hover effects, focus states, striped table rows and generated content.

## Features Implemented

### 1. Sticky Header
Used position: sticky, top: 0 and z-index: 10 to keep the header visible while scrolling.

### 2. Featured Speaker Card
Added the card--featured class to the first speaker card.
Used position: relative on the card and position: absolute on the Keynote badge.

### 3. Hover States
Added hover effects to navigation links and buttons to improve interaction.

### 4. Focus States
Added visible focus outlines to navigation links, buttons and form inputs to support keyboard navigation.

### 5. Striped Schedule
Used nth-child(even) to create alternating row backgrounds and first-child to make the first schedule row bold.

### 6. Required Form Fields
Added the form__label--required class to required labels.
Used the ::after pseudo-element to generate a red asterisk.
Kept the required attribute on the name and email inputs.

### 7. Generated Content
Used the .hero__title::before pseudo-element to add a decorative quotation mark before the hero heading.

## Documentation Questions

**Why does the card need position: relative?**

The card needs position: relative so the absolutely positioned Keynote badge is placed relative to the card rather than the entire page.

**Why is the required attribute still needed next to the ::after asterisk?**

The asterisk is only a visual indicator. The required attribute provides actual HTML form validation and prevents submission when required fields are empty.

## Conclusion

Task 3 improves the DevMeet event page with CSS positioning, interactive states, accessible focus indicators, striped schedule rows and generated decorative content.
