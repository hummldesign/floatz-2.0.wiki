**Table of contents**
* [Boxes](#boxes)
* [Layouters](#layouters)
* [Clearing the float](#clearing-the-float)
* [Whitespace handling](#whitespace-handling)
* [Layout examples](#layout-examples)

## Boxes

The basic layout element in floatz is a box. Boxes are left floated (this is where floatz got its name from) and are by default 100% wide.

| Box            | Description            |
| -------------- | ---------------------- |
| .flz-box       | Box element            |
| .flz-scrollbox | Scrollable box element |

The example shows the use of basic box elements. Each box is shown in a separate line.

```
<div class="flz-box">
  box 1
</div>
<div class="flz-box">
  box 2
</div>
<div class="flz-box">
  box 3
</div>
```
See it in action: https://codepen.io/floatz/pen/yLNXpJp

Boxes can be easily customised with basic CSS.
```
.header {
  background-color: blue;
  color: white;
}
...
<div class="flz-box header">
  box 1
</div>
```
See it in action: https://codepen.io/floatz/pen/wvaepPd

## Layouters

Layouters are used to customise the width of boxes in a layout - this is the way how multi column layouts are created. The floating behaviour ensures that boxes are shown next to each other. 

Responsive layouters are used to change the width of boxes according to specific screen sizes.

| Layouter           | Description       | Parameter and values                                     |
| ------------------ | ----------------- | -------------------------------------------------------- |
| .flz-&lt;width&gt; | Standard layouter | &lt;width&gt; - value in %: *5, 10, 15, 20, 25, 30, 33, 35, 40, 45, 50, 55, 60, 65, 66, 70, 75, 80, 85, 90, 95, 100* |
| .flz-&lt;width&gt;[-&lt;operator&gt;]-&lt;screensize&gt; | Responsive layouter | &lt;width&gt; - Value in %<br />Optional: &lt;operator&gt; - Less than equal (*lte*) or greater then equal (*gte*)<br>&lt;screensize&gt; - *XXS, XS, S, M, L, XL, XXL* |

The example shows the use of layouters. All boxes are shown side by side in one row.

```
<div class="flz-box flz-33">
  box 1
</div>
<div class="flz-box flz-33">
  box 2
</div>
<div class="flz-box flz-33">
  box 3
</div>
```
See it in action: https://codepen.io/floatz/pen/QWbgadM

This example shows how the width of each box can be influenced using responsive layouters.

```
<div class="flz-box flz-33 flz-50-lte-m flz-100-lte-xs">
  box 1
</div>
<div class="flz-box flz-33 flz-50-lte-m flz-100-lte-xs">
  box 2
</div>
<div class="flz-box flz-33 flz-100-lte-m">
  box 3
</div>
```
See it in action: https://codepen.io/floatz/pen/rNVwpmZ

## Clearing the float

By default all boxes left float next to each other into the same row as long as the sum of all layouters is 100%. In case a box should be manually forced into a new row, floatz offers the follwing classes:

| Layouter           | Description               | Parameter and values                                            |
| ------------------ | ------------------------- | --------------------------------------------------------------- |
| .flz-clear         | Clears the float of a box |                                                                 |
| .flz-clear[-&lt;operator&gt;]-&lt;screensize&gt; | Responsive clearing | &lt;operator&gt; - Less than equal (*lte*) or greater then equal (*gte*)<br>&lt;screensize&gt; *XXS, XS, S, M, L, XL, XXL* |

The need for clearing the float gets relevant when boxes contain some content and as a result each box has a different height. Because left floating boxes ALWAYS float to the top left, it can happen that a box that should appear in the next row floats into the first row.

```
<!-- First row -->
<div class="flz-box flz-33">
  Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. 
</div>
<div class="flz-box flz-33">
  Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ...
</div>
<div class="flz-box flz-33">
  Lorem ipsum dolor sit amet, consetetur sadipscing elitr ...
</div>
<!-- Second row -->
<div class="flz-box flz-33">
  Lorem ipsum dolor sit amet, consetetur sadipscing elitr ...
</div>
```
See it in action: https://codepen.io/floatz/pen/bGdrbqK

The last box can be pushed into the next row by clearing the float.

```
<!-- First row -->
<div class="flz-box flz-33">
  ...
</div>
<div class="flz-box flz-33">
  ...
</div>
<div class="flz-box flz-33">
  ...
</div>
<!-- Second row -->
<div class="flz-box flz-33 flz-clear">
  ...
</div>
```
See it in action: https://codepen.io/floatz/pen/dyozbKW

Another solution to hinder boxes floating to undesired positions is to use nested boxes instead of clearing. It adds some extra markup to the page but is the most secure option.
```
<!-- First row -->
<div class="flz-box">
  <div class="flz-box flz-33">
    ...
  </div>
  <div class="flz-box flz-33">
    ...
  </div>
  <div class="flz-box flz-33">
    ...
  </div>
</div>
<!-- Second row -->
<div class="flz-box">
  <div class="flz-box flz-33">
    ...
  </div>
</div>
```
See it in action: https://codepen.io/floatz/pen/zYGdOmr

## Whitespace handling

As described under [[Basic Concepts|02_Basic Concepts]] each block element in floatz gets a padding by default. This includes boxes as well. As soon as block elements are nested multiple times the padding adds up in an undesirable way.

The example shows two 50% boxes containing headers, paragraphs and lists which form a nice whitespace of 1em in total between each element. Because the body itself also has a padding the whitespace gets slightly too big.

```
<div class="flz-box flz-50">
  <h1>This is a headline</h1>
  <p>
    ...
  </p>
  <ul>
    <li>List item</li>
    <li>List item</li>
    <li>List item</li>
    <li>List item</li>
  </ul>
  <h2>This is a headline</h2>
  <p>
    ...
  </p>
</div>
<div class="flz-box flz-50">
  <h1>This is a headline</h1>
  <p>
    ...
  </p>
  <ul>
    <li>List item</li>
    <li>List item</li>
    <li>List item</li>
    <li>List item</li>
  </ul>
  <h2>This is a headline</h2>
  <p>
    ...
  </p>
</div>

```
See it in action: https://codepen.io/floatz/pen/PoqOOoO

To solve this situation floatz provides a specific class to remove the auto-whitespace. The improved example shows how the padding can be removed from the boxes using *flz-nospacer*.

```
<div class="flz-box flz-50 flz-nospacer">
  ...
</div>
<div class="flz-box flz-50 flz-nospacer">
   ...
</div>
```
See it in action: https://codepen.io/floatz/pen/KKpyyqY

## Layout example

The following example shows how boxes and whitespaces are used to create more complex layouts based on a classic page layout scenario.

```
<body>
  <header class="flz-box">
    Header
  </header>
  <nav class="flz-box">
    Navigation
  </nav>
  <main class="flz-box flz-nospacer">
    <aside class="flz-box flz-25 flz-nospacer">
      <p>
        Side Menu
      </p>
    </aside>
    <article class="flz-box flz-75 flz-nospacer">
      <div class="flz-box flz-nospacer">
        <h1>Headline</h1>
        <p>
          Lorem ipsum dolor sit amet ...
        </p>
      </div>
      <div class="flz-box flz-50 flz-nospacer">
        <h1>Headline</h1>
        <p>
          Lorem ipsum dolor sit amet ...
        </p>
      </div>
      <div class="flz-box flz-50 flz-nospacer">
        <h1>Headline</h1>
        <p>
          Lorem ipsum dolor sit amet ...
        </p>
      </div>
    </article>
  </main>
  <footer class="flz-box">
    Footer
  </footer>
</body>
```
See it in action: https://codepen.io/floatz/pen/PoqOOJe