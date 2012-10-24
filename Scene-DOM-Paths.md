RenderTooblox3 defines a syntax called "Scene DOM Paths", which facilitate working with XML files.  RenderTooblox3 works with a few kinds of XML file:
* Collada scene files
* Mitsuba [Adjustments Files]
* PBRT [Adjustments files]

XML is nice because it allows RenderToolbox3 to read and write file data through a convenient [Document Object Model](http://en.wikipedia.org/wiki/Document_Object_Model), aka DOM, instead of reading plain text. Scene DOM Paths are a way to specify parts of an XML file that the DOM should access.

#### XML Structure
XML files use a structured syntax based on **elements** and **attributes**.

**Elements** give XML files a tree-like structure: every element has a parent element, and some elements have child elements.  All elements have a string name, and some elements also store a string value.

**Attributes** are attached to elements, and describe them.  Each attribute is attached to one element, and an element may have any number of attributes.  All attributes have a string name and a string value.

Here is an XML example, taken from a Collada scene file:
```
      <node id="Icosphere" type="NODE">
        <translate sid="location">0 0 0</translate>
        <rotate sid="rotationZ">0 0 1 0</rotate>
        <rotate sid="rotationY">0 1 0 0</rotate>
        <rotate sid="rotationX">1 0 0 0</rotate>
        <scale sid="scale">1 1 1</scale>
        <instance_geometry url="#Icosphere-mesh">
          <bind_material>
            <technique_common>
              <instance_material symbol="Material" target="#Material-material"/>
            </technique_common>
          </bind_material>
        </instance_geometry>
      </node>
      <node id="Camera" type="NODE">
        <translate sid="location">0 0 5</translate>
        <rotate sid="rotationZ">0 0 1 0</rotate>
        <rotate sid="rotationY">0 1 0 0</rotate>
        <rotate sid="rotationX">1 0 0 0</rotate>
        <scale sid="scale">1 1 1</scale>
        <instance_camera url="#Camera-camera"/>
      </node>
```

#### Scene DOM Path Syntax