This is the layer element

Parameters and predefined values


| parameters    | default values| 
| ------------- |:-------------:|
| slippyLayer   |               |
| wmsLayer      |               | 
| name          |               | 
| opacity       | 1             | 

OSM example
```html
<leaf-element>
    <layer-element [slippyLayer]="'http://{s}.tile.osm.org/{z}/{x}/{y}.png'">
</layer-element>
</leaf-element>
```

WMS example
```html
<leaf-element>
    <layer-element 
		[wmsLayer]="'http://sedac.ciesin.columbia.edu/geoserver/wms'"
		[name]="'gpw-v3:gpw-v3-population-density_2000'"
		[opacity]=0.3></layer-element>
</leaf-element>
```