## Overview

`<lm-asset></lm-asset>`

The asset element is a way to load GLTF assets into a VR environment. The can either be placed directly into a lm-document, lm-div or lm-modal. Currently, the only file format that is supported is GLTF.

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
    If this is not defined, the asset is placed directly in front of the camera at the default-placement-location defined in lm-document.</td>
    <td>none</td>
  </tr>
  <tr>
    <td>offset</td>
    <td>This defines how far it is placed closer to the camera in the z axis relative to its default position. e.g. if this is 20 it will be brought forward 20 and have a shadow applied to it</td>
    <td>none</td>
  </tr>
  <tr>
    <td>src</td>
    <td>This is the url of the asset to be loaded into the VR scene. Currently, only GLTF files are supported.</td>
    <td>none</td>
  </tr>
  <tr>
    <td>radius</td>
    <td>This is the size of the asset when it is loaded into the scene. If this is not set, the asset will be loaded to the size it is defined in the original file.</td>
    <td>none</td>
  </tr>
  <tr>
    <td>active-animation</td>
    <td>This is the initial animation that the asset should be playing once it is loaded. The available animation names can be pulled from the getAnimationNames() JavaScript method.</td>
    <td>none</td>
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
  <tr>
    <td>x-rotation-speed</td>
    <td>This applys a consistant rotation on the asset in the X axis</td>
    <td>0</td>
  </tr>
  <tr>
    <td>y-rotation-speed</td>
    <td>This applys a consistant rotation on the asset in the Y axis</td>
    <td>0</td>
  </tr>
  <tr>
    <td>z-rotation-speed</td>
    <td>This applys a consistant rotation on the asset in the Z axis</td>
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
    If this is not defined, the video is placed directly in front of the camera at the default-placement-location defined in lm-document.</td>
    <td>none</td>
  </tr>
  <tr>
    <td>offset</td>
    <td>This defines how far it is placed closer to the camera in the z axis relative to its default position. e.g. if this is 20 it will be brought forward 20 and have a shadow applied to it</td>
    <td>none</td>
  </tr>
  <tr>
    <td>src</td>
    <td>This is the url of the asset to be loaded into the VR scene. Currently, only GLTF files are supported.</td>
    <td>none</td>
  </tr>
  <tr>
    <td>radius</td>
    <td>This is the size of the asset when it is loaded into the scene. If this is not set, the asset will be loaded to the size it is defined in the original file.</td>
    <td>none</td>
  </tr>
  <tr>
    <td>active-animation</td>
    <td>This sets the animation that the asset. The available animation names can be pulled from the getAnimationNames() JavaScript method.</td>
    <td>none</td>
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
  <tr>
    <td>xRotationSpeed</td>
    <td>This applys a consistant rotation on the asset in the X axis</td>
    <td>0</td>
  </tr>
  <tr>
    <td>yRotationSpeed</td>
    <td>This applys a consistant rotation on the asset in the Y axis</td>
    <td>0</td>
  </tr>
  <tr>
    <td>zRotationSpeed</td>
    <td>This applys a consistant rotation on the asset in the Z axis</td>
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
    <td>getAnimationNames</td>
    <td></td>
    <td>Retrieves an array of all the animations currently available for the asset.</td>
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
    <td>This event is fired whenever this asset is clicked within a scene.</td>
  </tr>
</table>