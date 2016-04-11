# Markup
Often you want use just some basic text styling: use a bold font here, some words emphasized with italic there, and that's it. Let's say we want to use different font types for the following sentence:
"Markup supports **bold**, _italic_, and **even _mixed_** _markup_."

If you want to do that using the standard API, it would look like this:

    Paragraph paragraph = new Paragraph();
    paragraph.addText("Markup supports ", 11, PDType1Font.HELVETICA);
    paragraph.addText("bold", 11, PDType1Font.HELVETICA_BOLD);
    paragraph.addText(", ", 11, PDType1Font.HELVETICA);
    paragraph.addText("italic", 11, PDType1Font.HELVETICA_OBLIQUE);
    paragraph.addText(", and ", 11, PDType1Font.HELVETICA);
    paragraph.addText("even ", 11, PDType1Font.HELVETICA_BOLD);
    paragraph.addText("mixed", 11, PDType1Font.HELVETICA_BOLD_OBLIQUE);
    paragraph.addText(" markup", 11, PDType1Font.HELVETICA_OBLIQUE);
    paragraph.addText(".\n", 11, PDType1Font.HELVETICA);
    document.add(paragraph);

That's annoying, isn't it? That's what the markup API is intended for. Use `*` to mark bold content, and `_` for italic. Let's do the same example with markup:

    Paragraph paragraph = new Paragraph();
    paragraph.addMarkup(
            "Markup supports *bold*, _italic_, and *even _mixed* markup_.\n", 11, 
            PDType1Font.HELVETICA, 
            PDType1Font.HELVETICA_BOLD,
            PDType1Font.HELVETICA_OBLIQUE,
            PDType1Font.HELVETICA_BOLD_OBLIQUE);
    document.add(paragraph);

To make things even more easy, you may specify only the font family instead:

    paragraph = new Paragraph();
    paragraph.addMarkup(
            "Markup supports *bold*, _italic_, and *even _mixed* markup_.\n",
            11, BaseFont.Helvetica);

Have a look at the complete example in [Markup.java](../blob/master/examples/Markup.java) and the resulting PDF [aligned.pdf](../blob/master/examples/markup.pdf)..