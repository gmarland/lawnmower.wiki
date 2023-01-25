## Overview

`<lm-text></lm-text>`

The text element is a way to display text blocks in a VR environment. The can either be placed directly into a lm-document, lm-div or lm-modal.

## Inner HTML

The contents for the text block are defined as part of tag body. An example may look as follows:

<pre>
&lt;lm-text&gt;
    This is the body.

    To this text block.
&lt;/lm-text&gt;
</pre>

This will lay the content out with the line breaks as defined. Inline styling is not currently supported.

## HTML Properties

<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
    <th>Default</th>
  </tr>
  <tr>
    <td>id</td>
    <td>The id of the HTML element on the page</td>
    <td>none</td>
  </tr>
  <tr>
    <td>position</td>
    <td>This is only applied if this is the root element. It is the position of the element within the scene and should be defined as "x,y,z"<br/><br/>
    If this is not defined, the text is placed directly in front of the camera at the default-placement-location defined in lm-document</td>
    <td>none</td>
  </tr>
  <tr>
    <td>offset</td>
    <td>This defines how far it is placed closer to the camera in the z axis relative to its default position. e.g. if this is 20 it will be brought forward 20 and have a shadow applied to it</td>
    <td>none</td>
  </tr>
  <tr>
    <td>width</td>
    <td>This is the width of the text block. If it is not defined, it will either expand to fill the remaining space of the parent layout or entirely contain it's text unwrappd, whichever is greater.</td>
    <td>none</td>
  </tr>
  <tr>
    <td>height</td>
    <td>This is the height of the text. If not defined, it will either expand to entirely contain it's text content</td>
    <td>none</td>
  </tr>
  <tr>
    <td>border-radius</td>
    <td>This is the curve on the corner of text container when drawn.</td>
    <td>0</td>
  </tr>
  <tr>
    <td>padding</td>
    <td>This is the space around the text block when drawn.</td>
    <td>0</td>
  </tr>
  <tr>
    <td>background-color</td>
    <td>This sets the background color of this text block.</td>
    <td>#ffffff</td>
  </tr>
  <tr>
    <td>font-family</td>
    <td>This sets the font family of this text block.</td>
    <td>Arial</td>
  </tr>
  <tr>
    <td>font-size</td>
    <td>This sets the font size of this text block.</td>
    <td>18</td>
  </tr>
  <tr>
    <td>font-color</td>
    <td>This sets the font color of this text block.</td>
    <td>#000000</td>
  </tr>
  <tr>
    <td>text-alignment</td>
    <td>This sets the alignment of text within the text block. This can be "Left", "Center" or "Right"</td>
    <td>Left</td>
  </tr>
  <tr>
    <td>text-decoration</td>
    <td>This sets the styling of text within the text block. This can be "bold", "italic" or "bold italic".</td>
    <td>none</td>
  </tr>
  <tr>
    <td>visible</id>
    <td>This sets if the text block is visible</td>
    <td>true</td>
  </tr>
</table>

## JavaScript Properties

These properties can be retrieved or set after retrieving the page element using standard JavaScript, such as document.getElementById().

<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
    <th>Default</th>
  </tr>
  <tr>
    <td>id</td>
    <td>The id of the HTML element on the page</td>
    <td>none</td>
  </tr>
  <tr>
    <td>text</td>
    <td>Setting this with JavaScript will update the contexts of the text block.</td>
  </tr>
  <tr>
    <td>position</td>
    <td>This is only applied if this is the root element. It is the position of the element within the scene and should be defined as "x,y,z"<br/><br/>
    If this is not defined, the div is placed directly in front of the camera at the default-placement-location defined in lm-document</td>
    <td>none</td>
  </tr>
  <tr>
    <td>offset</td>
    <td>This defines how far it is placed closer to the camera in the z axis relative to its default position. e.g. if this is 20 it will be brought forward 20 and have a shadow applied to it</td>
    <td>none</td>
  </tr>
  <tr>
    <td>width</td>
    <td>This is the width of the text block. If it is not defined, it will either expand to fill the remaining space of the parent layout or entirely contain it's text unwrappd, whichever is greater.</td>
    <td>none</td>
  </tr>
  <tr>
    <td>height</td>
    <td>This is the height of the text. If not defined, it will either expand to entirely contain it's text content</td>
    <td>none</td>
  </tr>
  <tr>
    <td>borderRadius</td>
    <td>This is the curve on the corner of text container when drawn.</td>
    <td>0</td>
  </tr>
  <tr>
    <td>padding</td>
    <td>This is the space around the text block when drawn.</td>
    <td>0</td>
  </tr>
  <tr>
    <td>backgroundColor</td>
    <td>This sets the background color of this text block.</td>
    <td>#ffffff</td>
  </tr>
  <tr>
    <td>fontFamily</td>
    <td>This sets the font family of this text block.</td>
    <td>Arial</td>
  </tr>
  <tr>
    <td>fontSize</td>
    <td>This sets the font size of this text block.</td>
    <td>18</td>
  </tr>
  <tr>
    <td>fontColor</td>
    <td>This sets the font color of this text block.</td>
    <td>#000000</td>
  </tr>
  <tr>
    <td>textAlignment</td>
    <td>This sets the alignment of text within the text block. This can be "Left", "Center" or "Right"</td>
    <td>Left</td>
  </tr>
  <tr>
    <td>textdecoration</td>
    <td>This sets the styling of text within the text block. This can be "bold", "italic" or "bold italic".</td>
    <td>none</td>
  </tr>
  <tr>
    <td>visible</id>
    <td>This sets if the text block is visible</td>
    <td>true</td>
  </tr>
</table>

## JavaScript Methods

These methods can be called after retrieving the page element using standard JavaScript, such as document.getElementById().

<table>
  <tr>
    <th>Method Name</th>
    <th>Arguments</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>getSceneObject</td>
    <td></td>
    <td>This returns the three.js Group object that is used with the scene.</td>
  </tr>
  <tr>
    <td>destroy</td>
    <td></td>
    <td>Calling this remove this element from the scene.</td>
  </tr>
</table>

## JavaScript Events

These methods can be listened for using addEventListener after finding the element using standard JavaScript, such as document.getElementById().

<table>
  <tr>
    <th>Event Name</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>click</td>
    <td>This event is fired whenever this text block is clicked within a scene.</td>
  </tr>
</table>