# Vertical Layout
The vertical layout is the default used in the document. It stacks paragraphs vertically on the page. 

## Pagination
If the remaining space on the page is not sufficient, it will ask the element whether it is [dividable](../blob/master/src/main/java/rst/pdfbox/layout/elements/Dividable.java), so the element itself can do its best to performa pagination. If this is not the case, the [cutter](../blob/master/src/main/java/rst/pdfbox/layout/elements/Cutter.java) is used, which simply cuts the element vertically into pieces.

## Alignment
If an element does not need all the space available horizontally, it will be aligned using the alignment provided by the [VerticalLayoutHint](../blob/master/src/main/java/rst/pdfbox/layout/elements/VerticalLayoutHint.java). By default, left alignment is used. You can see the result of using the alignment in example [Aligned.java](../blob/master/examples/Aligned.java) resp. [aligned.pdf](../blob/master/examples/aligned.pdf). `The VerticalLayoutHint` class defines some constants for simple alignment without any [margins](#margins). The following snippet creates a paragraph with right-aligned text, where the paragraph itself is centered horizontally on the page.

    paragraph = new Paragraph();
    paragraph.addText("Text is right aligned, and paragraph centered", 11,
        PDType1Font.HELVETICA);
    paragraph.setAlignment(Alignment.Right);
    paragraph.setMaxWidth(40);
    document.add(paragraph, VerticalLayoutHint.CENTER);

## Margins
The [VerticalLayoutHint](../blob/master/src/main/java/rst/pdfbox/layout/elements/VerticalLayoutHint.java) allows you to specify left, right, top and bottom margins that will be applied to the element to layout. See example [Margin.java](../blob/master/examples/Margin.java) resp. [Margin.pdf](../blob/master/examples/Margin.pdf). By default, the margins are `0`. The following snippet adds a paragraph right-aligned with a left and right margin of `150`, and a top margin of `20`.

    paragraph = new Paragraph();
    paragraph.addText(text3, 11, PDType1Font.HELVETICA);
    document.add(paragraph, new VerticalLayoutHint(Alignment.Right, 
        150, 150, 20, 0));
