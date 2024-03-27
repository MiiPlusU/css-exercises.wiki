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

By default, elements in a Flex context will shrink down to their minimum comfortable size along the primary axis. This often creates extra space.

We can specify how that space should be consumed with the flex-grow property
multiple children with flex-grow? extra space is divided between each child

flex grow example: grows proportionally
![image](https://github.com/MiiPlusU/css-exercises/assets/77511111/844fca67-ca1d-4fba-8c35-ebc514de9498)

flex shrink example: shrinks proportionally
![image](https://github.com/MiiPlusU/css-exercises/assets/77511111/dd44f7b3-f96a-4be7-912c-a4ac9872e446)

**flex-basis and width serve the same purpose, flex-basis is convention tho**
flex-shrink and flex-grow are multipliers, its all about the ratio of the children home boy
As we saw earlier, though, the shrinking algorithm will also try and preserve the proportions between siblings
there needs to be container space for flex-grow to work
there needs to be no container space for flex-shrink to work

**The Flexbox algorithm refuses to shrink a child below its minimum size. **
**Text inputs have a default minimum size of 170px-200px**
**For an element containing text, the minimum width is the length of the longest unbreakable string of characters.**
****setting min-width and min-height can bypass flex restrictions on shrinking and growing****

Flex Gap
![image](https://github.com/MiiPlusU/css-exercises/assets/77511111/87f87984-d348-4342-85e9-40a615c308c1)
gap is a relatively new addition to the Flexbox language, but it's been [implemented across all modern browsers](https://caniuse.com/?search=gap) since early 2021.

The margin property is used to add space around a specific element. In some layout modes, like Flow and Positioned, it can even be used to center an element, with margin: auto.

Most of the time when we work in two dimensions, we'll want to use CSS Grid, but Flexbox + flex-wrap definitely has its uses!
flex-wrap: wrap, we no longer have a single primary axis line that can skewer each item. Effectively, each row acts as its own mini flex container. Instead of 1 big skewer, each row gets its own skewer:
With flex-wrap: wrap, each item goes from row to stacked like a column when theres no space, it wraps around each other

### [Typical use cases of Flexbox](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout/Typical_Use_Cases_of_Flexbox)
Navigation:
[Space distributed outside the items](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout/Typical_Use_Cases_of_Flexbox#space_distributed_outside_the_items)
![image](https://github.com/MiiPlusU/css-exercises/assets/77511111/c6a5a841-9b21-45b7-a3a0-0bc6a918d90a)

[Space distributed within the items](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout/Typical_Use_Cases_of_Flexbox#space_distributed_within_the_items)
![image](https://github.com/MiiPlusU/css-exercises/assets/77511111/94e0aa4b-49cc-42a6-91fd-9615ca8982c3)

[Split navigation](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout/Typical_Use_Cases_of_Flexbox#split_navigation)
![image](https://github.com/MiiPlusU/css-exercises/assets/77511111/35a9db7b-13c9-48d1-8712-61fd46d7cb41)

[Center item](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout/Typical_Use_Cases_of_Flexbox#center_item)
![image](https://github.com/MiiPlusU/css-exercises/assets/77511111/6243a5ad-05ff-450b-964d-eb68e2655938)
As in the example above, make a container into a flex container, and then use either align-items on the parent element or target the flex item itself with align-self.

[Card layout pushing footer down](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout/Typical_Use_Cases_of_Flexbox#card_layout_pushing_footer_down)
![image](https://github.com/MiiPlusU/css-exercises/assets/77511111/c8312124-3e58-4599-b32c-fbc2931224a8)

[Media objects](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout/Typical_Use_Cases_of_Flexbox#media_objects)
![image](https://github.com/MiiPlusU/css-exercises/assets/77511111/f5e30ed3-540e-41aa-a385-de7b20df9340)

[Flipping the media object](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout/Typical_Use_Cases_of_Flexbox#flipping_the_media_object)
![image](https://github.com/MiiPlusU/css-exercises/assets/77511111/9dba0ddf-70d4-4a0a-b6bb-3dc050da9a4e)

Seems like flex 1 will make it block, flex auto will make it grow based on content and width provided I believe??
[Form controls](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout/Typical_Use_Cases_of_Flexbox#form_controls)
![image](https://github.com/MiiPlusU/css-exercises/assets/77511111/4cdd0fed-3a5d-4447-808d-338f370d17e4)

how he added an extra label
![image](https://github.com/MiiPlusU/css-exercises/assets/77511111/c1877dba-0c0f-497c-b016-a9dab27f2ee1)

### A Complete Guide to Flexbox (review)
Regular layout:
block is vertically based
inline is horizontally based
not flexible
based on block and inline directions

Flexbox layout:
Flexible, appropriate for components of app
Based on flex-flow directions

Grid layout:
Flexible, appropriate for larger scale layouts

![image](https://github.com/MiiPlusU/css-exercises/assets/77511111/880d9042-0b1e-4152-bc9c-057e9069fa14)

![image](https://github.com/MiiPlusU/css-exercises/assets/77511111/821d4afe-5d46-453a-b7bd-31e1dc26c925)

![image](https://github.com/MiiPlusU/css-exercises/assets/77511111/231bccfe-881b-4e16-b81c-fc46c2d71f62)

![image](https://github.com/MiiPlusU/css-exercises/assets/77511111/aa6294de-c469-4d6b-ae86-95816979f849)

![image](https://github.com/MiiPlusU/css-exercises/assets/77511111/88aa8189-a340-45da-805b-8ca8abfed956)
Note that that browser support for these values is nuanced. For example, space-between never got support from some versions of Edge, and start/end/left/right aren’t in Chrome yet. MDN [has detailed charts](https://developer.mozilla.org/en-US/docs/Web/CSS/justify-content). The safest values are flex-start, flex-end, and center.
`.container {
  align-items: stretch | flex-start | flex-end | center | baseline | first baseline | last baseline | start | end | self-start | self-end + ... safe | unsafe;
}`

There are also two additional keywords you can pair with these values: safe and unsafe. Using safe ensures that however you do this type of positioning, you can’t push an element such that it renders off-screen (e.g. off the top) in such a way the content can’t be scrolled too (called “data loss”).

![image](https://github.com/MiiPlusU/css-exercises/assets/77511111/ed0e633c-4a2c-4de5-8cb0-3c20209a0664)

![image](https://github.com/MiiPlusU/css-exercises/assets/77511111/b073a693-3614-425a-a319-8f955ad9949f)
`.container {
  align-content: flex-start | flex-end | center | space-between | space-around | space-evenly | stretch | start | end | baseline | first baseline | last baseline + ... safe | unsafe;
}`
_**Note: This property only takes effect on multi-line flexible containers, where flex-wrap is set to either wrap or wrap-reverse). A single-line flexible container (i.e. where flex-wrap is set to its default value, no-wrap) will not reflect align-content.**_

![image](https://github.com/MiiPlusU/css-exercises/assets/77511111/4dcab25b-e275-4c2b-b2c1-55432bf9b4b1)

`.container {
  display: flex;
  ...
  gap: 10px;
  gap: 10px 20px; /* row-gap column gap */
  row-gap: 10px;
  column-gap: 20px;
}`

Items
![image](https://github.com/MiiPlusU/css-exercises/assets/77511111/7ad08b7a-8765-4c59-921c-d49feaed28a6)
negative numbers are invalid

![image](https://github.com/MiiPlusU/css-exercises/assets/77511111/220d910d-7a58-458c-968b-7c28ab5621a1)
 It can be a length (e.g. 20%, 5rem, etc.) or a keyword. The auto keyword means “look at my width or height property”
If set to 0, the extra space around content isn’t factored in. If set to auto, the extra space is distributed based on its flex-grow value.

Flex
example
The default is 0 1 auto, but if you set it with a single number value, like flex: 5;, that changes the flex-basis to 0%, so it’s like setting flex-grow: 5; flex-shrink: 1; flex-basis: 0%;.
`.item {
  flex: none | [ <'flex-grow'> <'flex-shrink'>? || <'flex-basis'> ]
}`
**It is recommended that you use this shorthand property rather than set the individual properties. The shorthand sets the other values intelligently.**

![image](https://github.com/MiiPlusU/css-exercises/assets/77511111/feb48305-56c0-44f8-a5ea-263ba0dd6128)
`.item {
  align-self: auto | flex-start | flex-end | center | baseline | stretch;
}`
