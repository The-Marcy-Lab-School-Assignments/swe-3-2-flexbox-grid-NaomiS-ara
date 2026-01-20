# Short Response Questions

Answer the following questions in 2-4 sentences each. Be specific and use vocabulary from the lessons.

## Question 1: Flexbox Basics

What is the difference between a **flex container** and a **flex item**? How do you make an element a flex container?

**Your Answer:**
A flex container is the parent element that controls the layout of its children, while flex items are the direct children inside that container. Flex items respond to Flexbox properties like alignment, spacing, and sizing. You make an element a flex container by applying **display: flex** to it.

## Question 2: Main Axis vs Cross Axis

In Flexbox, what is the **main axis** and what is the **cross axis**? How do `justify-content` and `align-items` work with these axes?

**Your Answer:**
The main axis is the primary direction that flex items are laid out, which is horizontal by default when flex-direction: row is used. The cross axis runs perpendicular to the main axis. The justify-content property aligns items along the main axis, while align-items aligns items along the cross axis.

## Question 3: Flexbox vs Grid

When would you use **Flexbox** vs **CSS Grid**? Give an example of a layout that would be better suited for each.

**Your Answer:**
Flexbox is best used for one-dimensional layouts, where content flows in a single row or column, such as a navigation bar or header. CSS Grid is designed for two-dimensional layouts, controlling both rows and columns at the same time. For example, a product grid is better suited for Grid, while a header layout works well with Flexbox.

## Question 4: The `fr` Unit

What does the `fr` unit do in CSS Grid? Explain what `grid-template-columns: 1fr 2fr 1fr` would create.

**Your Answer:**
The fr unit represents a fraction of the available space in a CSS Grid container. It allows columns to resize proportionally based on available space. The rule grid-template-columns: 1fr 2fr 1fr creates three columns where the middle column is twice as wide as the two outer columns

## Question 5: Media Queries

What is a **media query** and why are they important for **responsive web design**? Write an example of a media query that applies styles for screens 768px and wider.

**Your Answer:**
A media query allows CSS to apply styles based on screen size or device characteristics. They are important for responsive web design because they let layouts adapt to different screen sizes. An example is:

```css
@media (min-width: 768px) {
  .container {
    display: flex;
  }
}
```

## Question 6: Mobile-First Design

What does **mobile-first design** mean? What are the benefits of taking a mobile-first approach versus a desktop-first approach?

**Your Answer:**
Mobile-first design means designing and styling a website for small screens first, then adding enhancements for larger screens using media queries. This approach improves performance and usability on mobile devices. It also encourages simpler, more focused layouts that scale up effectively for tablets and desktops.
