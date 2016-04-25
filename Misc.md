
## Apply line spacing to first line
Usually the line spacing - the spacing between to lines - is applied to the first line of a text block resp. paragraph also. This makes sense in a text flow in order to get a fluent look. But sometimes you want explicitely NO gap between the first line and whatever is above, this is what the property `applyLineSpacingToFirstLine` is good for. 

	Paragraph left = new Paragraph();
	// no line spacing for the first line
	left.setApplyLineSpacingToFirstLine(false);

This is demonstrated by the example [LineSpacing.java](../blob/master/examples/LineSpacing.java). We render a text block two times in two columns, the right column has line spacing for the first line (which is the default), in the left side the spacing is prohibited. The text block is added twice in each column, so you can also see the effect in a text flow:

![line spacing example](images/linespacing.png)

## Remove leading empty vertical space
The layout API is designed in order to add paragraph after paragraph without having to care about available space, page breaks etc. Since you sometimes have empty lines in or between paragraphs, it may come to the situation, where there are empty lines right to the begin of a new page. This is usually not what we want, text should start at the begin of the page. That's why the built-in layouts automatically remove empty lines - or more general: empty vertical space - at the begin of a page. This works both for the vertical and the column layout. The only exception here is `VerticalSpace`, since this is added explicitly and is also used for margins. But there may be the case where you don't want that behavior, that's why you can turn it off:

    ColumnLayout layout = new ColumnLayout(2, 10);
    layout.setRemoveLeadingEmptyVerticalSpace(false);
    document.add(layout);
    
See the following example of two columns, one time with empty-space removal turned off:

![leading space example](images/leadingSpace.png)

And now with empty vertical space removed (the default):

![leading space removed example](images/column.png)
