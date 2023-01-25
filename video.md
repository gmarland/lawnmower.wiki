## Overview

`<lm-video></lm-video>`

The video element is a way to display videos in a VR environment. The can either be placed directly into a lm-document, lm-div or lm-modal. They can be displayed inline, automatically pop out as part of a build in modal dialog or play in 360.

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
    If this is not defined, the video is placed directly in front of the camera at the default-placement-location defined in lm-document</td>
    <td>none</td>
  </tr>
  <tr>
    <td>offset</td>
    <td>This defines how far it is placed closer to the camera in the z axis relative to its default position. e.g. if this is 20 it will be brought forward 20 and have a shadow applied to it</td>
    <td>none</td>
  </tr>
  <tr>
    <td>src</td>
    <td>This is the url of the video to be played in the VR scene.</td>
    <td>none</td>
  </tr>
  <tr>
    <td>width</td>
    <td>This is the width of the video. If it is not defined, it will either expand to fill the remaining space of the parent layout or, without a parent element, size itself to the original video size.</td>
    <td>none</td>
  </tr>
  <tr>
    <td>height</td>
    <td>This is the height of the video. If the width and this are not defined,  it will size itself to the original image size</td>
    <td>none</td>
  </tr>
  <tr>
    <td>playback</td>
    <td>This determines if the video is played inline (in place), in a modal dialog that sits offset from the layout, or as a 360 video surrounding the camera. This can be set to "inline", "modal" or "360".</td>
    <td>inline</td>
  </tr>
  <tr>
    <td>placeholder</td>
    <td>This is the timestamp (in seconds) that is used as the preview image for the video before it is played to the user</td>
    <td>0.1</td>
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
    <td>id</td>
    <td>The id of the HTML element on the page</td>
    <td>none</td>
  </tr>
  <tr>
    <td>position</td>
    <td>This is only applied if this is the root element. It is the position of the element within the scene and should be defined as "x,y,z"<br/><br/>
    If this is not defined, the video is placed directly in front of the camera at the default-placement-location defined in lm-document</td>
    <td>none</td>
  </tr>
  <tr>
    <td>offset</td>
    <td>This defines how far it is placed closer to the camera in the z axis relative to its default position. e.g. if this is 20 it will be brought forward 20 and have a shadow applied to it</td>
    <td>none</td>
  </tr>
  <tr>
    <td>src</td>
    <td>This is the url of the video to be played in the VR scene.</td>
    <td>none</td>
  </tr>
  <tr>
    <td>width</td>
    <td>This is the width of the video. If it is not defined, it will either expand to fill the remaining space of the parent layout or, without a parent element, size itself to the original video size.</td>
    <td>none</td>
  </tr>
  <tr>
    <td>height</td>
    <td>This is the height of the video. If the width and this are not defined,  it will size itself to the original image size</td>
    <td>none</td>
  </tr>
  <tr>
    <td>playback</td>
    <td>This determines if the video is played inline (in place), in a modal dialog that sits offset from the layout, or as a 360 video surrounding the camera. This can be set to "inline", "modal" or "360".</td>
    <td>inline</td>
  </tr>
  <tr>
    <td>placeholder</td>
    <td>This is the timestamp (in seconds) that is used as the preview image for the video before it is played to the user</td>
    <td>0.1</td>
  </tr>
  <tr>
    <td>visible</id>
    <td>This sets if image is visible</td>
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
    <td>play</td>
    <td></td>
    <td>Calling this starts the video playing, as if it had been clicked</td>
  </tr>
  <tr>
    <td>pause</td>
    <td></td>
    <td>Calling this pauses the video, as if a playing video had been clicked</td>
  </tr>
  <tr>
    <td>reset</td>
    <td></td>
    <td>Calling this stops the video and resets its timestamp to 0</td>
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
    <td>This event is fired whenever this video is clicked within a scene.</td>
  </tr>
</table>