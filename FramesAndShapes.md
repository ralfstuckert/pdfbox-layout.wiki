# Frames and Shapes
It started with a question from a user: _How do I create a paragraph with a background?_ 

![black box](images/blackBox.png)

Well, this was not possible with the API, so I started to think what might be usefull in this context. _Ok, a background of course. What about a border? Margin and padding of course. And does it have to be rectangular?_ To come to the point: that's what the frame provides for you. It is container for any kind of element of the layout API, either existing or curstom elements. Let's see a simple example:

	Paragraph paragraph = new Paragraph();
	paragraph.addMarkup("Am I living in a box?", 11, BaseFont.Times);

	Frame frame = new Frame(paragraph);
	frame.setShape(new Rect());
	frame.setBorder(Color.black, new Stroke());
	frame.setPadding(10, 10, 5, 5);
	frame.setMargin(40, 40, 20, 10);

	document.add(box, VerticalLayoutHint.CENTER);

![simple box](images/simpleBox.png)

So what did we do here? We create a Frame containing the paragraph, set a rectangular shape, a black border and some padding and margin. Let's add some background color:

	frame.setBackgroundColor(Color.pink);

![simple box](images/simpleBoxPink.png)

You will find this and the following examples in [Frames.java](../blob/master/examples/Frames.java) resp. the result in ([frames.pdf](../raw/master/examples/frames.pdf)).


## Box Model
As already said, you can add margin, a border and padding. This is comparable to the CSS box model:

![box-model](images/box-model.png)

You may constrain the size of the Frame by specifying a(n optional) width and/or height. Be aware that these dimensions constrain the border box, means: it restricts the size of the content including the padding and border, but not the margin. Here's a frame using the width available in the document:

![black-box-wide](images/blackBoxWide.png)

Now let's constrain the width to 200:

	frame = new Frame(paragraph, 200f, null);

![black-box](images/blackBox.png)

## Shapes
If you want to give the frame a border or/and background, you need to specify a shape. You already saw the simplest shape, the rect. But there are more shapes to use, e.g. the elipsis:

	paragraph = new Paragraph();
	paragraph.addMarkup("{color:#aa00aa}*Ain't no rectangle*", 22, BaseFont.Helvetica);
	paragraph.setAlignment(Alignment.Center);
	frame = new Frame(paragraph, 300f, 100f);
	frame.setShape(new Elipsis());
	frame.setBorder(Color.green, new Stroke(2));
	frame.setBackgroundColor(Color.pink);
	frame.setPadding(50, 0, 35, 0);

![elipsis](images/elipsis.png)

Another shape is the `RoundRect`, which is rectangle with potentially rounded corners:

	frame.setShape(new RoundRect(10));

![round rect](images/roundRectFrame.png)

The Frame also supports pagination by simply creating a new frame, if the content does not fit on the current page:

![frame pagination](images/framePaginate.png)

And you are not restricted to the given shapes, just create your own ones. Either by implementing the interface `Shape`, or - even easier - extend `AbstractShape`, where you just have to implement the path of the shape.

#Using Shapes with the Low Level API
You may use shapes also in the low-level API simply by calling the `draw()` resp. `fill()` method of shape.

	Shape shape = new RoundRect(20);
	shape.draw(document, contentStream, new Position(x, y), 
	           width, height, Color.blue, new Stroke(), null);

See the example in [LowLevelText.java](../blob/master/examples/LowLevelText.java) resp. the result in ([lowleveltext.pdf](../raw/master/examples/lowleveltext.pdf)).





