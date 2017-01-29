This is the polyline element

parameters and predefined values


| parameters    |type| default values| description |
| ------------- |:---|:-------------:|:------------|
| latlngs       |Input| ```[[52.6, -1.1],[52.605, -1.1], [52.606, -1.105], [52.697, -1.109]]``` ||
| mouseover     |Input|               | |
| onclick       |Input|               | |
| Options       |Input| leaflet's default| |
| polyline       |Internal| | |
| inheritedOptions       |Internal| | |
| originalObject       |Internal| | |
| globalId       |Internal| | Unique Identifier|

this element implements the following [pattern](https://github.com/elasticrash/Angular2.leaflet.component/wiki/ng-content-for-popups-in-elements) for popup content 

fill from Options is always false

examples 

```html
<polyline-element [latlngs]="[[52.6, -1.1],[52.605, -1.1], [52.606, -1.105], [52.697, -1.109]]">
</polyline-element>
```
