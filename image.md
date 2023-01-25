## Overview

`<lm-image></lm-image>`

The image element is a way to display images in a VR environment. The can either be placed directly into a lm-document, lm-div or lm-modal. They can be displayed inline or automatically pop out as part of a build in modal dialog.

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
    If this is not defined, the image is placed directly in front of the camera at the default-placement-location defined in lm-document</td>
    <td>none</td>
  </tr>
  <tr>
    <td>offset</td>
    <td>This defines how far it is placed closer to the camera in the z axis relative to its default position. e.g. if this is 20 it will be brought forward 20 and have a shadow applied to it</td>
    <td>none</td>
  </tr>
  <tr>
    <td>src</td>
    <td>This is the url of the image to be displayed in the VR scene.</td>
    <td>none</td>
  </tr>
  <tr>
    <td>width</td>
    <td>This is the width of the image. If it is not defined, it will either expand to fill the remaining space of the parent layout or, without a parent element, size itself to the original image size.</td>
    <td>none</td>
  </tr>
  <tr>
    <td>height</td>
    <td>This is the height of the image. If the width and this are not defined,  it will size itself to the original image size</td>
    <td>none</td>
  </tr>
  <tr>
    <td>border-radius</td>
    <td>This is the curve on the corner of image container when drawn.</td>
    <td>0</td>
  </tr>
  <tr>
    <td>modal</td>
    <td>Whether this image should automatically show in a modal dialog when clicked.</td>
    <td>false</td>
  </tr>
  <tr>
    <td>visible</id>
    <td>This sets if image is visible</td>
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
    <td>position</td>
    <td>This is only applied if this is the root element. It is the position of the element within the scene and should be defined as "x,y,z"<br/><br/>
    If this is not defined, the image is placed directly in front of the camera at the default-placement-location defined in lm-document</td>
    <td>none</td>
  </tr>
  <tr>
    <td>offset</td>
    <td>This defines how far it is placed closer to the camera in the z axis relative to its default position. e.g. if this is 20 it will be brought forward 20 and have a shadow applied to it</td>
    <td>none</td>
  </tr>
  <tr>
    <td>src</td>
    <td>This is the url of the image to be displayed in the VR scene.</td>
    <td>none</td>
  </tr>
  <tr>
    <td>width</td>
    <td>This is the width of the image. If it is not defined, it will either expand to fill the remaining space of the parent layout or, without a parent element, size itself to the original image size.</td>
    <td>none</td>
  </tr>
  <tr>
    <td>height</td>
    <td>This is the height of the image. If the width and this are not defined,  it will size itself to the original image size</td>
    <td>none</td>
  </tr>
  <tr>
    <td>borderRadius</td>
    <td>This is the curve on the corner of image container when drawn.</td>
    <td>0</td>
  </tr>
  <tr>
    <td>modal</td>
    <td>Whether this image should automatically show in a modal dialog when clicked.</td>
    <td>false</td>
  </tr>
  <tr>
    <td>visible</id>
    <td>This sets if the image is visible</td>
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
    <td>This event is fired whenever this image is clicked within a scene.</td>
  </tr>
</table>
