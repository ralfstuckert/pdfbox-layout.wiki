# Column Layout
The column layout is quite similar to the [vertical layout](Vertical-Layout) in that it stacks paragraphs vertically, and provides the features for alignment and margins. The difference is, that it divides a page into multiple columns. When you create a [ColumnLayout](../blob/master/src/main/java/rst/pdfbox/layout/elements/render/ColumnLayout.java), you must specify the number of columns, and inter-column spacing. The following snippet creates a `ColumnLayout`with 2 columns and a spacing of `10`.

    new ColumnLayout(2, 10)
    
When the end of a page is reached, the column layout simply 'paginates' to the next column, if there is one left on the page. Otherwise a new column on the next page will be started. There is not much more to tell about that, just have a look at the example [Columns.java](../blob/master/examples/Columns.java) and the resulting PDF [columns.pdf](../blob/master/examples/columns.pdf).

![column example](images/column.png)
