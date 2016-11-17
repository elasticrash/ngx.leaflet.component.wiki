This is the leaflet-group component

Wrap around around any common type elements to create a group

| parameters    | default values| description|
| ------------- |:-------------:|:-------------:|
| name          |               | the name for the layercontrol |

examples

```html
<leaflet-group>
	<marker-element [lat]=52.6 [lon]=-1.1 [mouseover]="'marker A'"></marker-element>
	<marker-element [lat]=52.65 [lon]=-1.15 [mouseover]="'marker B'"></marker-element>
</leaflet-group>
```

```html
<leaflet-group>
	<circle-element [lat]=52.62 [lon]=-1.12 [radius]=180></circle-element>
	<circle-element [lat]=52.63 [lon]=-1.13 [radius]=180 [Options]="{color:'#576887', weight:6}"></circle-element>
</leaflet-group>
```