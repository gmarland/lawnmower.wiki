## Overview

`<lm-360video></lm-360video>`

The 360 video element is a way to display 350 videos in a VR environment. The can either be placed directly into a lm-document and is not affected by being placed in a lm-div or lm-modal.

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
    <td>src</td>
    <td>This is the url of the video to be played in the VR scene.</td>
    <td>none</td>
  </tr>
  <tr>
    <td>video-radius</td>
    <td>This determines the distance from the camera the shell of the 360 video is places</td>
    <td>600</td>
  </tr>
  <tr>
    <td>video-width-segments</td>
    <td>How many segments the width of the 360 video shell is made from. The more segments the smoother the shell but it will be less performant</td>
    <td>60</td>
  </tr>
  <tr>
    <td>video-height-segments</td>
    <td>How many segments the height of the 360 video shell is made from. The more segments the smoother the shell but it will be less performant</td>
    <td>60</td>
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
    <td>src</td>
    <td>This is the url of the video to be played in the VR scene.</td>
    <td>none</td>
  </tr>
  <tr>
    <td>videoRadius</td>
    <td>This determines the distance from the camera the shell of the 360 video is places</td>
    <td>600</td>
  </tr>
  <tr>
    <td>videoWidthSegments</td>
    <td>How many segments the width of the 360 video shell is made from. The more segments the smoother the shell but it will be less performant</td>
    <td>60</td>
  </tr>
  <tr>
    <td>videoHeightSegments</td>
    <td>How many segments the height of the 360 video shell is made from. The more segments the smoother the shell but it will be less performant</td>
    <td>60</td>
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
    <td>play</td>
    <td></td>
    <td>Calling this starts the video playing. It will automatically start the video and hide all other element</td>
  </tr>
  <tr>
    <td>pause</td>
    <td></td>
    <td>Calling this pauses the video.</td>
  </tr>
  <tr>
    <td>reset</td>
    <td></td>
    <td>Calling this stops the video and resets its timestamp to 0</td>
  </tr>
  <tr>
    <td>close</td>
    <td></td>
    <td>Closes the 360 and restores all other scene elements</td>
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
    <td>getSceneObject</td>
    <td></td>
    <td>This returns the three.js Group object that is used with the scene.</td>
  </tr>
  <tr>
    <td>click</td>
    <td>This event is fired whenever this video is clicked within a scene.</td>
  </tr>
</table>