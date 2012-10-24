RenderTooblox3 defines a syntax called "Scene DOM Paths", which facilitate working with XML files.  RenderTooblox3 works with a few kinds of XML file:
* Collada scene files
* Mitsuba [Adjustments Files]
* PBRT [Adjustments files]

XML is nice because it allows RenderToolbox3 to read and write file data through a convenient [Document Object Model](http://en.wikipedia.org/wiki/Document_Object_Model), aka DOM.  The DOM provides access to specific parts of a file, based on the XML structure.

