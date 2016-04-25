# Getting Started
PDFBox-Layout acts as a layer on top of PDFBox that performs some basic layout operations for you:
* word wrapping
* text alignment
* paragraphs 
* pagination

The API actually has two parts: the (low-level) text layout API, and the document layout API. 

## The Text Layout API
The text layout API is thought for direct usage with the low level PDFBox API. You may organize text into blocks, do word wrapping, alignment, and highlight text with markup. For more details on this API see [[Text API|Text-API]].

## The Document Layout API
The ingredients of the document layout API are documents, paragraphs and layouts. It is thought to easily create complete PDF documents from scratch, and performs things like word-wrapping, paragraph layout and pagination for you. 

### A simple Document
Let's start with a simple example [HelloDoc.java](../blob/master/examples/HelloDoc.java):

![simple document example](images/hello.png)

    Document document = new Document(Constants.A4, 40, 60, 40, 60);

    Paragraph paragraph = new Paragraph();
    paragraph.addText("Hello Document", 20, PDType1Font.HELVETICA);
    document.add(paragraph);

    final OutputStream outputStream = new FileOutputStream("hellodoc.pdf");
    document.save(outputStream);

We start with creating a Document, which acts as a container for elements like e.g. paragraphs. You specify the media box - A4 in this case - and the left, right, top and bottom margin of the document. The margins are applied to each page. After that we create a paragraph which is a container for text fragments. We add a text `"Hello Document"` with the font type `HELVETICA` and size `20` to the paragraph. That's it, let's save it to a file. You can see the result in the [hellodoc.pdf](../blob/master/examples/hellodoc.pdf).

### Alignment
By default, paragraphs are stacked vertically by the [[vertical layout|Vertical-Layout]]. But what about the alignment of text and paragraphs? On the paragraph you may set the text alignment. When adding a paragraph to a document, you may specify a layout hint. Since default is `VerticalLayout`, you must use a `VerticalLayoutHint` (other hints are ignored). By that you give a hint to the layout on how to apply extra horizontal space. In the following example we will create several small paragraphs which are bounded by a max width. This actually leads to word-wrapping the paragraphs, since the text is longer than the given max width. We will use different alignments for text and paragraphs to demonstrate the possibilities, see [Aligned.java](../blob/master/examples/Aligned.java). The text itself describes how the text and paragraphs are aligned, you can see the result in [aligned.pdf](../blob/master/examples/aligned.pdf).

    Document document = new Document(Constants.A4, 40, 60, 40, 60);
    Paragraph paragraph = new Paragraph();
    paragraph.addText("This is some left aligned text", 11,
        PDType1Font.HELVETICA);
    paragraph.setAlignment(Alignment.Left);
    paragraph.setMaxWidth(40);
    document.add(paragraph, VerticalLayoutHint.LEFT);

    paragraph = new Paragraph();
    paragraph.addText("This is some centered text", 11,
        PDType1Font.HELVETICA);
    paragraph.setAlignment(Alignment.Center);
    paragraph.setMaxWidth(40);
    document.add(paragraph, VerticalLayoutHint.CENTER);

    paragraph = new Paragraph();
    paragraph.addText("This is some right aligned text", 11,
        PDType1Font.HELVETICA);
    paragraph.setAlignment(Alignment.Right);
    paragraph.setMaxWidth(40);
    document.add(paragraph, VerticalLayoutHint.RIGHT);

    paragraph = new Paragraph();
    paragraph.addText("Text is right aligned, and paragraph centered", 11,
        PDType1Font.HELVETICA);
    paragraph.setAlignment(Alignment.Right);
    paragraph.setMaxWidth(40);
    document.add(paragraph, VerticalLayoutHint.CENTER);

    final OutputStream outputStream = new FileOutputStream("aligned.pdf");
    document.save(outputStream);

    
### Layout
The paragraphs in a document are sized and positioned using a layout strategy. By default, paragraphs are stacked vertically by the [[vertical layout|Vertical-Layout]]. An alternative to this is the [[column layout|Column-Layout]], which allows you to arrange the paragraphs in mulitiple columns on a page. 

But you may also set an absolute position on an element. If this is set, the layout will ignore this element, and render it directly at the given position. In the [Letter.java](../blob/master/examples/Letter.java) example this is used to position a footer, you can see the result in [letter.pdf](../blob/master/examples/letter.pdf).

    float hMargin = 40;
    float vMargin = 50;
    Document document = new Document(Constants.A4, hMargin, hMargin,
        vMargin, vMargin);
    ...

    paragraph = new Paragraph();
    paragraph.addMarkup("*Sanctus est:* Lorem ipsum dolor consetetur "
        + "sadipscing sed diam nonumy eirmod tempor invidunt", 6,
        BaseFont.Times);
    paragraph.setAbsolutePosition(new Position(hMargin, vMargin));
    document.add(paragraph);

### Word Wrapping
Word wrapping is performed on a text block (see [[Text API|Text-API]]) or a paragraph, if a [maximum width](../blob/master/src/main/java/rst/pdfbox/layout/text/WidthRespecting.java) is defined. The text container will do its best to not exceed the maximum width by word wrapping the text. You may either directly set a maximum width, or let the [layout](#layout) dictate a width due to page boundaries resp. other layout constraints. See the [alignment](#alignment) example for a directly set max width, and the [pagination](#pagination) example for text wrapped by page boundaries.

### Pagination
As you add more and more paragraphs to the document, the layout automatically creates a new page if the content does not fit completely on the current page. Elements have different strategies how they will  [divide](../blob/master/src/main/java/rst/pdfbox/layout/elements/Dividable.java) on multiple pages. Text is simply split by lines. Images may decide to either split, or - if they fit completely on the next page - to introduce some vertical spacer in order to be drawn on the next page. Anyway, you can always insert a [NEW_PAGE](../blob/master/src/main/java/rst/pdfbox/layout/elements/ControlElement.java) element to trigger a new page.

### Misc
On the [[Misc|Misc]] page are some more special features which might useful in some situations, just check it out.
