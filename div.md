## Overview

`<lm-div></lm-div>`

This is the main tool for creating layouts in the VR scene. It works much like a regular HTML div but generates itself within a 3D environment.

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
    If this is not defined, the div is placed directly in front of the camera at the default-placement-location defined in lm-document</td>
    <td>none</td>
  </tr>
  <tr>
    <td>layout</td>
    <td>This defines how the child elements to the lm-div are layed out. The can be "Column" or "Row".</td>
    <td>Row</td>
  </tr>
  <tr>
    <td>offset</td>
    <td>This defines how far it is placed closer to the camera in the z axis relative to its default position. e.g. if this is 20 it will be brought forward 20 and have a shadow applied to it</td>
    <td>none</td>
  </tr>
  <tr>
    <td>width</td>
    <td>This is the width of the lm-div. If it is not defined, it will either expand to fill the remaining space of the parent layout or entirely contain it's child element, whichever is greater.</td>
    <td>none</td>
  </tr>
  <tr>
    <td>height</td>
    <td>This is the height of the lm-div. If not defined, it will either expand to entirely contain it's child element</td>
    <td>none</td>
  </tr>
  <tr>
    <td>border-radius</td>
    <td>This is the curve on the corner of div when drawn.</td>
    <td>0</td>
  </tr>
  <tr>
    <td>margin</td>
    <td>This is the space between the child elements when they are layed out within this lm-div.</td>
    <td>0</td>
  </tr>
  <tr>
    <td>padding</td>
    <td>This is the space around the child elements when the are layed out within this lm-div.</td>
    <td>0</td>
  </tr>
  <tr>
    <td>background-color</td>
    <td>This sets the background color of this div. If not defined, the div will be transparent.</td>
    <td>none</td>
  </tr>
  <tr>
    <td>vertical-align</td>
    <td>This sets how the child elements to the lm-div are aligned vertically, in context to the div. This may be "Top", "Middle" or "Bottom".</td>
    <td>Top</td>
  </tr>
  <tr>
    <td>horizontal-align</td>
    <td>This sets how the child elements to the lm-div are aligned horizontally, in context to the div. This may be "Left", "Center" or "Right".</td>
    <td>Center</td>
  </tr>
  <tr>
    <td>item-vertical-align</td>
    <td>This sets how the child elements to the lm-div are aligned vertically, in context to each other. This may be "Top", "Middle" or "Bottom".</td>
    <td>Top</td>
  </tr>
  <tr>
    <td>item-horizontal-align</td>
    <td>This sets how the child elements to the lm-div are aligned horizontally, in context to each other. This may be "Left", "Center" or "Right".</td>
    <td>Center</td>
  </tr>
  <tr>
    <td>x-rotation</td>
    <td>This is the rotation, in degrees, that this element should be rotated on X axis</td>
    <td>0</td>
  </tr>
  <tr>
    <td>y-rotation</td>
    <td>This is the rotation, in degrees, that this element should be rotated on Y axis</td>
    <td>0</td>
  </tr>
  <tr>
    <td>z-rotation</td>
    <td>This is the rotation, in degrees, that this element should be rotated on Z axis</td>
    <td>0</td>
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
    <td>position</td>
    <td>This is only applied if this is the root element. It is the position of the element within the scene and should be defined as "x,y,z"<br/><br/>
    If this is not defined, the div is placed directly in front of the camera at the default-placement-location defined in lm-document</td>
    <td>none</td>
  </tr>
  <tr>
    <td>layout</td>
    <td>This defines how the child elements to the lm-div are layed out. The can be "Column" or "Row".</td>
    <td>Row</td>
  </tr>
  <tr>
    <td>offset</td>
    <td>This defines how far it is placed closer to the camera in the z axis relative to its default position. e.g. if this is 20 it will be brought forward 20 and have a shadow applied to it</td>
    <td>none</td>
  </tr>
  <tr>
    <td>width</td>
    <td>This is the width of the lm-div. If it is not defined, it will either expand to fill the remaining space of the parent layout or entirely contain it's child element, whichever is greater.</td>
    <td>none</td>
  </tr>
  <tr>
    <td>height</td>
    <td>This is the height of the lm-div. If not defined, it will either expand to entirely contain it's child element</td>
    <td>none</td>
  </tr>
  <tr>
    <td>borderRadius</td>
    <td>This is the curve on the corner of div when drawn.</td>
    <td>0</td>
  </tr>
  <tr>
    <td>margin</td>
    <td>This is the space between the child elements when they are layed out within this lm-div.</td>
    <td>0</td>
  </tr>
  <tr>
    <td>padding</td>
    <td>This is the space around the child elements when the are layed out within this lm-div.</td>
    <td>0</td>
  </tr>
  <tr>
    <td>backgroundColor</td>
    <td>This sets the background color of this div. If not defined, the div will be transparent.</td>
    <td>none</td>
  </tr>
  <tr>
    <td>verticalAlign</td>
    <td>This sets how the child elements to the lm-div are aligned vertically, in context to the div. This may be "Top", "Middle" or "Bottom".</td>
    <td>Top</td>
  </tr>
  <tr>
    <td>horizontalAlign</td>
    <td>This sets how the child elements to the lm-div are aligned horizontally, in context to the div. This may be "Left", "Center" or "Right".</td>
    <td>Center</td>
  </tr>
  <tr>
    <td>itemVerticalAlign</td>
    <td>This sets how the child elements to the lm-div are aligned vertically, in context to each other. This may be "Top", "Middle" or "Bottom".</td>
    <td>Top</td>
  </tr>
  <tr>
    <td>itemHorizontalAlign</td>
    <td>This sets how the child elements to the lm-div are aligned horizontally, in context to each other. This may be "Left", "Center" or "Right".</td>
    <td>Center</td>
  </tr>
  <tr>
    <td>xRotation</td>
    <td>This is the rotation, in degrees, that this element should be rotated on X axis</td>
    <td>0</td>
  </tr>
  <tr>
    <td>yRotation</td>
    <td>This is the rotation, in degrees, that this element should be rotated on Y axis</td>
    <td>0</td>
  </tr>
  <tr>
    <td>zRotation</td>
    <td>This is the rotation, in degrees, that this element should be rotated on Z axis</td>
    <td>0</td>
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
    <td>append</td>
    <td>element - An lm element such as lm-div, lm-text, etc</td>
    <td>This method will append the element to this lm-div's child elements.</td>
  </tr>
  <tr>
    <td>prepend</td>
    <td>element - An lm element such as lm-div, lm-text, etc</td>
    <td>This method will prepend the element to this lm-div's child elements.</td>
  </tr>
  <tr>
    <td>removeElement</td>
    <td>element - An lm element such as lm-div, lm-text, etc</td>
    <td>This method will remove the element to this lm-div's child elements.</td>
  </tr>
  <tr>
    <td>destroy</td>
    <td></td>
    <td>Calling this remove this element from the scene.</td>
  </tr>
</table>