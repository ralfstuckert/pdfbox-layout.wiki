# Indentation and List
This new API allows you to indent parts of a paragraph. An indentation may have a label which may be used to build e.g. lists. All this can be done with markup also, see the [Markup](Markup) wiki page for more information on this.

## Simple Indentation
Let's start with a simple indentation described in [Indentation.java](../blob/master/examples/Indentation.java): 

    Document document = new Document(Constants.A4, 40, 60, 40, 60);
    Paragraph paragraph = new Paragraph();
    paragraph.addMarkup(
        "This is an example for the new indent feature. Let's do some empty space indentation:\n",
            11, BaseFont.Times);
    paragraph.add(new Indent(50, SpaceUnit.pt));
    paragraph.addMarkup("Here we go indented.\n", 11, BaseFont.Times);
    paragraph.addMarkup(
        "The Indentation holds for the rest of the paragraph, or... \n",
        11, BaseFont.Times);
    paragraph.add(new Indent(70, SpaceUnit.pt));
    paragraph.addMarkup("any new indent comes.\n", 11, BaseFont.Times);
    document.add(paragraph);

You can see the result of this in [indentation.pdf](../blob/master/examples/indentation.pdf):

![indentation example](images/indentation.png)

## Indentation with Label
As already said, an indentation may have a label. It was intended to be used to create lists, but it's not restricted to that. Let's try another example from [Indentation.java](../blob/master/examples/Indentation.java):

    paragraph = new Paragraph();
    paragraph
        .addMarkup(
            "New paragraph, now indentation is gone. But we can indent with a label also:\n",
            11, BaseFont.Times);
    paragraph.add(new Indent("This is some label", 100, SpaceUnit.pt, 11,
        PDType1Font.TIMES_BOLD));
    paragraph.addMarkup("Here we go indented.\n", 11, BaseFont.Times);
    paragraph
        .addMarkup(
            "And again, the Indentation holds for the rest of the paragraph, or any new indent comes.\nLabels can be aligned:\n",
            11, BaseFont.Times);
    paragraph.add(new Indent("Left", 100, SpaceUnit.pt, 11,
        PDType1Font.TIMES_BOLD, Alignment.Left));
    paragraph.addMarkup("Indent with label aligned to the left.\n", 11,
        BaseFont.Times);
    paragraph.add(new Indent("Center", 100, SpaceUnit.pt, 11,
        PDType1Font.TIMES_BOLD, Alignment.Center));
    paragraph.addMarkup("Indent with label aligned to the center.\n", 11,
        BaseFont.Times);
    paragraph.add(new Indent("Right", 100, SpaceUnit.pt, 11,
        PDType1Font.TIMES_BOLD, Alignment.Right));
    paragraph.addMarkup("Indent with label aligned to the right.\n", 11,
        BaseFont.Times);
    document.add(paragraph);

![indentation with label](images/indentationWithLabel.png)

## Lists
After all, indentations where introduced in order to support list, so let's build one. It's nothing but indentation with a label, where the label is a bullet character:

    paragraph = new Paragraph();
    paragraph.addMarkup(
        "So, what can you do with that? How about lists:\n", 11,
        BaseFont.Times);
    paragraph.add(new Indent(bulletOdd, 4, SpaceUnit.em, 11,
        PDType1Font.TIMES_BOLD, Alignment.Right));
    paragraph.addMarkup("This is a list item\n", 11, BaseFont.Times);
    paragraph.add(new Indent(bulletOdd, 4, SpaceUnit.em, 11,
        PDType1Font.TIMES_BOLD, Alignment.Right));
    paragraph.addMarkup("Another list item\n", 11, BaseFont.Times);
    paragraph.add(new Indent(bulletEven, 8, SpaceUnit.em, 11,
        PDType1Font.TIMES_BOLD, Alignment.Right));
    paragraph.addMarkup("Sub list item\n", 11, BaseFont.Times);
    paragraph.add(new Indent(bulletOdd, 4, SpaceUnit.em, 11,
        PDType1Font.TIMES_BOLD, Alignment.Right));
    paragraph.addMarkup("And yet another one\n", 11, BaseFont.Times);
    document.add(paragraph);

![list example](images/list.png)

## Ordered Lists with Enumerators
Ordered lists are quite helpful to structure and reference text. You already have all ingredients to build an ordered lists; just use increasing numbers as labels, and that's it. _What would I need an API for to do that?!?_  How about a list with roman numbers:

    RomanEnumerator e1 = new RomanEnumerator();
    LowerCaseAlphabeticEnumerator e2 = new LowerCaseAlphabeticEnumerator();
    paragraph = new Paragraph();
    paragraph.addMarkup("Also available with indents: Enumerators:\n", 11,
        BaseFont.Times);
    paragraph.add(new Indent(e1.next() + ". ", 4, SpaceUnit.em, 11,
        PDType1Font.TIMES_BOLD, Alignment.Right));
    paragraph.addMarkup("First item\n", 11, BaseFont.Times);
    paragraph.add(new Indent(e1.next() + ". ", 4, SpaceUnit.em, 11,
        PDType1Font.TIMES_BOLD, Alignment.Right));
    paragraph.addMarkup("Second item\n", 11, BaseFont.Times);
    paragraph.add(new Indent(e2.next() + ") ", 8, SpaceUnit.em, 11,
        PDType1Font.TIMES_BOLD, Alignment.Right));
    paragraph.addMarkup("A sub item\n", 11, BaseFont.Times);
    paragraph.add(new Indent(e2.next() + ") ", 8, SpaceUnit.em, 11,
        PDType1Font.TIMES_BOLD, Alignment.Right));
    paragraph.addMarkup("Another sub item\n", 11, BaseFont.Times);
    paragraph.add(new Indent(e1.next() + ". ", 4, SpaceUnit.em, 11,
        PDType1Font.TIMES_BOLD, Alignment.Right));
    paragraph.addMarkup("Third item\n", 11, BaseFont.Times);
    document.add(paragraph);

![enumerators](images/enumerators.png)

Enumerators ease the task of generating ordered lists programmatically (and the [[markup API|Markup]] could not live without 'em ;-). Currently the following enumerators are supported:

 - ArabicEnumerator (1, 2, 3, 4...)
 - RomanEnumerator (I, II, III, IV...)
 - LowerCaseRomanEnumerator (i, ii, iii, iv...)
 - AlphabeticEnumerator (A, B, C, D...)
 - LowerCaseAlphabeticEnumerator (a, b, c, d...)


