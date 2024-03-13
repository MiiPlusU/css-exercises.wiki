# Flexbox Explained:

A **flex container** is any element that has display: flex on it. A **flex item** is any element that lives directly inside of a flex container.

![image](https://github.com/MiiPlusU/css-exercises/assets/77511111/f526da61-3cad-46a8-8ff5-0d8a0b7907f1)

Somewhat confusingly, any element can be both a flex container and a flex item. Said another way, you can also put display: flex on a flex item and then use flexbox to arrange its children.

![image](https://github.com/MiiPlusU/css-exercises/assets/77511111/e9f9dbd7-7b04-446f-972d-22a207a1e9cd)

Creating and nesting multiple flex containers and items is the primary way we will be building up complex layouts. The following image was achieved using only flexbox to arrange, size, and place the various elements. Flexbox is a very powerful tool.

![image](https://github.com/MiiPlusU/css-exercises/assets/77511111/e836be12-6d7c-4fde-8884-52478f5be889)

The flex declaration is actually a shorthand for 3 properties that you can set on a flex item.

Shorthand properties are CSS properties that let you set the values of multiple other CSS properties simultaneously. Using a shorthand property, you can write more concise (and often more readable) stylesheets, saving time and energy.

Source: [Shorthand properties on MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Shorthand_properties)

In this case, flex is actually a shorthand for flex-grow, flex-shrink and flex-basis.

![image](https://github.com/MiiPlusU/css-exercises/assets/77511111/46cf56ea-8db0-4d3f-a3e0-8259ec883856)

if flex shorthand is defined with only one property, its being applied to flex-grow.

so basically, flex: 1 is flex 1, 1, 0, meaning flex-grow: 1, flex-shrink: 1, flex-basis: 0.

### Flex Grow
If all the flex items have flex: 1 and one has flex: 2, then the one that has flex 2 will be double the otehrs 

### Flex Shrink
Flex shrink only works if the flex container is smaller than the flex items
The default shrink factor is flex-shrink: 1
an item with flex-shrink: 0 will not shrink

Flex elements will attempt to fill the space of their parent element, not always respecting width.

### Flex Basis
flex-basis sets the initial size of the flex item. 0% is the default and ignores width declarations, auto checks for width declaration. if the first valu of flex is a positive number, flex-basis defaults to 0, otherwise the default is actually auto.
flex: 1 1 auto is equivalent to using flex: auto

In practice you will likely not be using complex values for flex-grow, flex-shrink or flex-basis. Generally, you’re most likely to use declarations like flex: 1; to make divs grow evenly and flex-shrink: 0 to keep certain divs from shrinking.