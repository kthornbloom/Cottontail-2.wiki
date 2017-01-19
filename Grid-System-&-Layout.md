# Grids

## Basic Grid
Cottontail has a 12 column grid system. First, define a grid div. We use `grid` rather than `row` because you can set up many columns within a grid, which would then wrap.

`<div class="grid"></div>`

If you would like the columns to have padding, add the `grid-pad` class:

`<div class="grid grid-pad"></div>`

Next, you may add columns with class names based on the 12 column layout. For two 50% columns, it would look like this:

```
<div class="grid grid-pad">
    <div class="col-6">Column 1</div>
    <div class="col-6">Column 2</div>
</div>
```

## Responsive Grids

If you would like your columns to stack at a certain viewpoint, simply add it to your grid class like so:

```
<div class="grid-720 grid-pad">
    <div class="col-6">Column 1</div>
    <div class="col-6">Column 2</div>
</div>
```

In the example above, the columns will stack on top of each other when the viewport is less than or equal to 720 pixels wide. Available viewport sizes are:
* 960
* 720
* 512

## Stepped Responsive Grids
Sometimes it's helpful to have columns go from 25%, to 50%, before finally reaching 100% in width as the viewport size decreases. For this mode, use a class with `stepped` in between grid and your final viewport width like this:
```
<div class="grid-stepped-720 grid-pad">
    <div class="col-3">Column 1</div>
    <div class="col-3">Column 2</div>
    <div class="col-3">Column 3</div>
    <div class="col-3">Column 4</div>
</div>
```
In the above example, the columns will start at 25% in width. When the viewport is 960px wide, they will break down to 50%. When the viewport is 720px wide, they will change to the full 100% width.

## Automatic Layout Grids
Lets say you are going to use a four column layout, but you aren't sure where this layout will be placed. (We're thinking in CMS terms here) Setting a certain width won't work because we may not know the overall available width ahead of time. This would normally result in columns which are too small or wide. For this problem, there is a third method. Do not declare a breakpoint, but instead add `data-grid-min="200"` where the value corresponds to the smallest size that the columns should ever get. 

```
<div class="grid grid-pad" data-grid-min="200">
    <div class="col-3">Column 1</div>
    <div class="col-3">Column 2</div>
    <div class="col-3">Column 3</div>
    <div class="col-3">Column 4</div>
</div>
```

Using this method, a javascript function will measure the overall size, the size of the columns, and the minimum size you declare. It will then determine the best width to set the columns so they fill the space but never get smaller than your minimum size. 

**Note:** Since this method relies on javascript, it's best to use as a last resort.

#Content Alignment
You may set the content within a div to align with the alignment classes:
* `.align-tr` - Top Right
* `.align-br` - Bottom Right
* `.align-bl` - Top Right
* `.align-tl` - Top Right
* `.align-c` - Top Right

You can also set a breakpoint width in the class to determine when the alignment should be unset:

`<div class="col-6 align-c-720">Test</div>`

In this example, the content would be centered until the viewport is less than 720px wide, at which point it would go back to the default alignment. 