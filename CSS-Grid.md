# CSS GRID

CSS grid is another new way to layout things on a page in CSS and leave the antiquated practice of floats. Below are a list of grid properties that will help you created a grid in your CSS

## Properties
### display: grid;
This starts your grid. You need this in order to create a grid in CSS.

### grid-column-start
This starts a grid element in a specific column of the grid. This can stretch the item over cells of a grid.

### grid-column-end
This ends a grid element in a specific column of the grid. This can stretch the item over cells of a grid.

### grid-column
This is a property that lets you do both grid-column-start and -end in the same property. The format is grid-column: (start) / (end). (i.e. grid-column: 3 / 4).

### grid-row-start
This starts a grid element in a specific row of the grid. This can stretch the item over cells of a grid.

### grid-row-end
This ends a grid element in a specific row of the grid. This can stretch the item over cells of a grid.

### grid-row
This is a property that lets you do both grid-row-start and -end in the same property. The format is grid-row: (start) / (end) (i.e. grid-row: 3 / 4)

### grid-area
This property allows you to do grid-column and grid-row in the same property. The format is grid-area: (row-start) / (column-start) / (row-end) / (column-end). (i.e. grid-area: 3 / 4 / 4 / 5)

### order
This property can override grid placement, sort of like z-index.

### grid-template-columns
This property sets the number of columns and the width of the columns as well. For example. to create 5 columns each 20% wide: grid-template-columns: 20% 20% 20% 20% 20%;

### grid-template-rows
This property sets the number of rows and the width of the rows as well. For example. to create 5 rows each 20% wide: grid-template-rows: 20% 20% 20% 20% 20%;

### grid-template
This property allows you to set both grid-template-columns and grid-template-rows in the same property. The format is grid-template: (template-rows) / (template-columns).  (i.e. grid-template: 50% 50% / 50% 50%)