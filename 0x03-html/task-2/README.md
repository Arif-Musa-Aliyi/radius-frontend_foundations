# Task 2 - Semantic Structure & Multi-Page Architecture

## Heading Outlines

### index.html

- H1: Welcome to AR Training Center
  - H2: Our Courses
  - H2: Learning Path
  - H2: Course Categories

### about.html

- H1: About AR Training Center
  - H2: Who We Are
    - H3: Our Mission
    - H3: Our Vision
  - H2: Our Values
  - H2: Extra Information

### schedule.html

- H1: Training Schedule
  - H2: Available Courses

### register.html

- H1: Course Registration
  - H2: Registration Form

---

## Semantic Element Choices

### about.html

#### Section: Who We Are

I used this section to group information about the identity and purpose of AR Training Center.

#### Article: Our Mission

I used an article because the mission statement can stand alone as a complete and meaningful piece of content.

#### Article: Our Vision

I used an article because the vision statement is independent content that makes sense on its own.

#### Section: Our Values

I used a section to organize content related to the values and principles of the training center.

#### Aside: Extra Information

I used an aside because the information is related to the page but is not essential to the main content.

### schedule.html

#### Section: Available Courses

I used a section to group all course schedule information under one heading.

### register.html

#### Section: Registration Form

I used a section to group the registration form and related information together.

### index.html

#### Section: Our Courses

I used a section to organize information about the courses offered by the training center.

#### Section: Learning Path

I used a section to group the steps learners follow during their training journey.

#### Section: Course Categories

I used a section to organize courses into related categories.

### Div Usage

No div elements were used because semantic HTML elements such as header, nav, main, section, article, aside, and footer were more appropriate for the content and page structure.

---

## strong vs b

The `strong` element gives semantic importance to text. Screen readers and other assistive technologies can recognize that the content is important.

The `b` element only makes text visually bold and does not add semantic meaning.

### Example

```html
<strong>Important Notice</strong> <b>Bold Text</b>
```
