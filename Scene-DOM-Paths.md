RenderTooblox3 defines a syntax called "Scene DOM Paths", which facilitates working with XML files.  RenderTooblox3 works with a few kinds of XML file:
* Collada scene files
* Mitsuba [Adjustments Files]
* PBRT [Adjustments Files]

XML is nice because it allows RenderToolbox3 to read and write file data through a convenient [Document Object Model](http://en.wikipedia.org/wiki/Document_Object_Model), aka DOM, instead of reading and writing plain text. Scene DOM Paths specify which parts of an XML file the DOM should access.

#### Overview of XML Structure
XML files use a structured syntax based on **elements** and **attributes**.

**Elements** give XML files a tree-like structure: every element has a parent, and some elements have children.  All elements have a string name, and some elements have a string value.

**Attributes** are attached to elements, and describe them.  Each attribute is attached to one element, and an element may have any number of attributes.  All attributes have a string name and a string value.

Here is an XML example, taken from a Collada scene file:
```
      <node id="Camera" type="NODE">
        <translate sid="location">0 0 5</translate>
        <rotate sid="rotationZ">0 0 1 0</rotate>
        <rotate sid="rotationY">0 1 0 0</rotate>
        <rotate sid="rotationX">1 0 0 0</rotate>
        <scale sid="scale">1 1 1</scale>
        <instance_camera url="#Camera-camera"/>
      </node>
```
In this example there are 7 **elements**.  Their names are `node`, `translate`, `rotate`, `scale`, and `instance_camera`.  The `node` element is the parent of all the other elements.  The rest are child elements.

The `node` element has two **attributes**, named `id` and `type`, with values `Camera` and `NODE`.  Each child element has one attribute, named `sid` or `url`.

Note that 3 of the child elements have the same name, `rotate`.  But you can tell them apart by looking at the value of the `sid` attribute.

For more about XML, see the [W3Schools tutorial](http://www.w3schools.com/xml/).

#### Sample Scene DOM Path
Scene DOM Paths are also based on **elements** and **attributes**.  Each Scene DOM Path starts with the unique identifier a parent element, descends through names of child elements, and ends with the name of an element or attribute.

For example, this Scene DOM Path specifies the x-rotation value of the Camera in the XML example above:
```
Camera:rotate|sid=rotationX
```
The path has a few parts:
* `Camera` means, "Start with the element whose 'id' attribute has the value 'Camera'".
* `:rotate` means, "Descend through a child element whose name is 'rotate'.
* `:rotate|sid=rotationX` means, "Descent through a child element whose name is 'rotate', and whose 'sid' attribute has the value 'rotationX'.

Since the path ends with a child element, it indicates the string value of the element.  In this example, the value is `1 0 0 0`.

Read on for more about the Scene DOM Path syntax

#### Scene DOM Path Syntax.
