## Basic Layout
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

In the example above, the columns will stack on top of each other when the viewport is less than or equal to 720 pixels wide.

## Stepped Responsive Grids
Sometimes it's helpful to have columns go from 25%, to 50%, before finally reaching 100% in width as the viewport size decreases. 