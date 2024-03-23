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
flex-basis sets the initial size of the flex item. 0% is the default and ignores width declarations, auto checks for width declaration. **if the first value of flex is a positive number, flex-basis defaults to 0, otherwise the default is actually auto.**
flex: 1 1 auto is equivalent to using flex: auto
A preferred size of 0 must have a unit to avoid being interpreted as a flexibility

In practice you will likely not be using complex values for flex-grow, flex-shrink or flex-basis. Generally, you’re most likely to use declarations like flex: 1; to make divs grow evenly and flex-shrink: 0 to keep certain divs from shrinking.

### Basic Values of Flex
flex: initial is, flex: 0 1 auto, flex initial basically sets the item to its default values

flex: auto is the same as flex: 1 1 auto, which sizes the item based on width and height properties, makes them fully flexible, they absorb any free space along the main axis. if all items are either flex: auto, flex: initial: or flex: none, any positive space after the items have been sized will be distributed evenly

flex: none is equivalent to flex: 0 0 auto, which bases size off of width and height, this makes them inflexible because they are not allowed to shrink or grow

flex: <positive number> 1 0 makes the flex item flexible, sets the flex basis to 0, meaning it is initially not sized according to its content, the size is not set explicitly, it starts from 0

### Components of flexibility
there are short and longhand properties of flexibility, you can use independent longhand to control specific properties
**flex shorthand is recommended over flex-grow, negative numbers are invalid**
**flex shorthand is recommended over flex-shrink, negative numbers are invalid**
**flex shorthand is recommended over flex-basis**
if flex-basis is set to auto, the browser will use the content to determine size, if flex basis is set to a value, it'll start at that value?

### MDN Docs Flex Demo
/* One value, width/height: flex-basis */
flex: 10em; its like font size of the element
flex: 30%; item will grow 30% in proportion to the container size
flex: min-content; item will adjust to the minimum size of its content

/* Global values */ These properties control inheritance, state, and reset flex properties
flex: inherit; inherits its flex property from its parent
flex: initial; flex 0, 1, auto, will remove any previous customizations and restore to initial state of flex property
flex: revert; undoes changes to its flex, refers to its parent element for flex values, otherwise does a flex-initial
flex: revert-layer; undoes changes to its flex, refers to its parent element in the current layer for flex values, changes only within the current layer, same rule applies otherwise as flex: revert
flex: unset; combo of inherit and initial, sets the flex value to its inherited value if one exists, otherwise does a flex initial

By default flex items don't shrink below their minimum content size. To change this, set the item's [min-width](https://developer.mozilla.org/en-US/docs/Web/CSS/min-width) or [min-height](https://developer.mozilla.org/en-US/docs/Web/CSS/min-height)

flex-basis: 1%; - The initial main size of the flex item is set to 1% of the flex container's main size
flex-basis: 1; - The initial main size of the flex item is set to 1

flex: 4% 1 auto;
flex: 4 1 auto;
flex: 4px 1 auto;
all of these first values do the same thing, the flex item will grow four times as much as other flex items


### Axes
flex-grow: 1 would not work the same on flex-direction: column because flex-basis defaults to 0 meaning no height to adjust to because empty divs by default have a height of 0, but flex-grow: 1 or flex 1 1 auto or putting a height on the flex container will fix that. 

When using flex: column, flex-basis: refers to height for obvious reasons

flex-direction: row is default behavior for block level elements, which are adjusted by width, flex-column they default to their height, so that's the complex one

block-level elements default to the full width of their parent.

__**There are situations where the behavior of flex-direction could change if you are using a language that is written top-to-bottom or right-to-left, but you should save worrying about that until you are ready to start making a website in Arabic or Hebrew.**__

### Alignment
you have to remove flex: 1 from the item for these properties to work because that fills up available space
obviously to align you'd have to apply the alignment to the container
justify-content: space-between aligns items equally across the main axis
justify-content: center aligns items in the center across the main axis
align-items: center aligns items along the cross axis
ie if flex-direction: column, the main axis is vertical so the cross axis is horizontal
ie if flex-direction: row, the main axis is horizontal, so the cross axis is vertical
gap is a new property that works like margin, adds space between items
example use '''gap: 8px'''


### Interactive Guide To Flexbox
CSS is comprised of different layout algorithms called layout modes, and each layout mode has its own sub language.
Default layout mode is flow layout, flexbox is another layout mode
when display: flex, creates flex formatting context, parent container flex will result in child elements as flex
Each layout algorithm has a specific use case, the default flow layout is used to create digital docs, it is essentially Microsoft word
CSS Grid is another layout mode, and solves different problems meaning different use cases
Flexbox is all about orienting things in rows and columns
flex-direction being based on a primary and cross axis is unique to flexbox

children will be positioned by default according to 2 rules
Primary axis: Children will be bunched up at the start of the container.
Cross axis: Children will stretch out to fill the entire container.

justify-content:
space-between
space-around
flex-start
flex-end
center
space-evenly

align-items:
stretch
flex-start
center
flex-end
baseline

![image](https://github.com/MiiPlusU/css-exercises/assets/77511111/8ea1d10a-0626-478d-bd27-2e3abb507042)

**align-self as opposed to justify-content and align-items is applied to the child element not the container, it has the same properties as align-items**

**why is there an align-self, but not a justify-self??**
justify — to position something along the primary axis.
align — to position something along the cross axis.
content — a group of “stuff” that can be distributed.
items — single items that can be positioned individually.

![image](https://github.com/MiiPlusU/css-exercises/assets/77511111/396773bf-802b-476e-8888-3d98a0fd591e)

There's no justify-items for the same reason that there's no justify-self; when it comes to the primary axis, we have to think of the items as a group, as content that can be distributed.
**align-content does exist**

![image](https://github.com/MiiPlusU/css-exercises/assets/77511111/392c30ed-e7a4-4c03-9e5b-bd19db0aaf1c)
In Flexbox, however, the width property is implemented differently. It's more of a suggestion than a hard constraint.
The specification has a name for this: the hypothetical size. It's the size an element would be, in a perfect utopian world, with nothing getting in the way.
Alas, things are rarely so simple. In this case, the limiting factor is that the parent doesn't have room for a 2000px-wide child. And so, the child's size is reduced so that it fits.

CSS is essentially a collection of layout modes. Each layout mode is an algorithm that can implement or redefine each CSS property. We provide an algorithm with our CSS declarations (key/value pairs), and the algorithm decides how to use them.

To put it simply: In a Flex row, flex-basis does the same thing as width. In a Flex column, flex-basis does the same thing as height.
flex-basis allows us to set the hypothetical size of an element in the primary-axis direction, regardless of whether that's horizontal or vertical.

Not exactly the same
In general, we can use width and flex-basis interchangeably in a Flex row, but there are some exceptions. For example, the width property affects replaced elements like images differently than flex-basis. Also, width can reduce an item below its minimum size, while flex-basis can't.

It's well outside the scope of this blog post, but I wanted to mention it, because you may occasionally run into edge-cases where the two properties have different effects.