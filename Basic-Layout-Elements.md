**Table of contents**
* [Boxes](#boxes)
* [Layouters](#layouters)
* [Clearing the float](#clearing-the-float)
* [Whitespace handling](#whitespace-handling)
* [Layout example](#layout-example)

## Boxes

The basic layout element in **floatz** is a box. Boxes are left floated (this is where **floatz** got its name from) and are by default 100% wide.
```
.flz-box
.flz-scrollbox
```
The example shows the use of basic box elements. Each box is shown in a separate line.

![Boxes](https://user-images.githubusercontent.com/39214572/77254245-24e6ff00-6c60-11ea-8de0-74c8cab21505.png)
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

Boxes can be easily customized with basic CSS.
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

Layouters are used to customize the width of boxes in a layout - this is the way how multi column layouts are created. The floating behavior ensures that boxes are shown next to each other. 

Responsive layouter variants are used to change the width of boxes according to specific screen sizes.

```
.flz-<width>[-<operator>][-<screensize>]
```
| Parameter    | Mandatory | Values                                                   |
| ------------ | --------- | -------------------------------------------------------- |
| &lt;width&gt;      | yes       | Width in %: *5, 10, 15, 20, 25, 30, 33, 35, 40, 45, 50, 55, 60, 65, 66, 70, 75, 80, 85, 90, 95, 100* |
| &lt;operator&gt;   | no        | Less than or equal: *lte*, greater than or equal: *gte* |
| &lt;screensize&gt; | no        | Screen size / breakpoint: *xxs, xs, s, m, l, xl, xxl* |

The example shows the use of layouters. All boxes are shown side by side in one row.

![Layouter](https://user-images.githubusercontent.com/39214572/77254244-24e6ff00-6c60-11ea-85a7-82e6156e8af5.png)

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

![Responsive Layouter](https://user-images.githubusercontent.com/39214572/77254243-244e6880-6c60-11ea-95c7-0ae4cbb098b7.png)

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

By default all boxes float left next to each other into the same row as long as the sum of all layouters is 100%. As soon as the sum is above 100% boxes float to a new row. In case a box should be manually forced into a new row, **floatz** offers the following classes:

```
.flz-clear[-<operator>][-<screensize>]
```
| Parameter          | Mandatory | Values                                                   |
| ------------------ | --------- | -------------------------------------------------------- |
| &lt;operator&gt;   | no        | Less than or equal: *lte*, greater than or equal: *gte* |
| &lt;screensize&gt; | no        | Screen size / breakpoint: *xxs, xs, s, m, l, xl, xxl* |

The need for clearing the float gets relevant when boxes contain some content and as a result each box has a different height. Because left floating boxes ALWAYS float to the top left, it can happen that a box that should appear in the next row floats into the first row.

![Clearing the float I](https://user-images.githubusercontent.com/7689394/77254789-7349cd00-6c63-11ea-928d-84d31a28a3b1.png)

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

The last box can be forced into a next row by clearing the float.

![Clearing the float II](https://user-images.githubusercontent.com/7689394/77254788-72b13680-6c63-11ea-9f3c-e65b4d105aa4.png)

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

As described under [[Basic Concepts]] each block element in **floatz** gets a padding by default. This includes boxes as well. As soon as block elements are nested multiple times the padding adds up in an undesirable way.

The example shows two 50% boxes containing headers, paragraphs and lists which form a nice vertical whitespace of 1em in total between each element. Because the body and the boxes also have a default padding the horizontal whitespace gets slightly too big.

![Whitespace I](https://user-images.githubusercontent.com/7689394/77716181-d4fc9500-6fdd-11ea-9205-b15ae594cd47.png)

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

To solve this situation **floatz** provides a specific class to remove the auto-whitespace.

```
.flz-nospacer
```
The improved example shows how the padding can be removed from the boxes using this class.

![Whitespace II](https://user-images.githubusercontent.com/7689394/77716179-d463fe80-6fdd-11ea-9345-db468f169466.png)
 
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

![Layout Example](https://user-images.githubusercontent.com/39214572/78422873-dcb5dc80-7662-11ea-8733-ae0ee8e65403.png)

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