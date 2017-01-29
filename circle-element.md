This is the circle element

parameters and predefined values


| parameters    |type| default values| description|
| ------------- |:-----|:-------------:|:--------|
| lat           |Input| 52.6          ||
| lon           |Input| -1.1          | |
| radius        |Input| 20            | |
| mouseover     |Input|               | |
| onclick       |Input|               | |
| Options       |Input| leaflet's default| | 

circle-element implements the following pattern for popup content [re](https://github.com/elasticrash/Angular2.leaflet.component/wiki/ng-content-for-popups-in-elements)

examples

with lat lon and default [options](http://leafletjs.com/reference-1.0.0.html#path) inherited from path
```html
<circle-element [lat]=52.65 [lon]=-1.15>
popup text
</circle-element>
```
with lat lon and overriden color property from the default [options](http://leafletjs.com/reference-1.0.0.html#path) inherited from path
```html
<circle-element [lat]=52.63 [lon]=-1.13 [radius]=180 [Options]="{color:'#576887'}">
</circle-element>
```

