This is the marker element

parameters and predefined values


| parameters    |type| default values| description |
| ------------- |:---|:-------------:|:------------|
| lat           |Input| 52.6          ||
| lon           |Input|-1.1          | |
| mouseover     |Input|               | |
| onclick       |Input|               | |
| iconUrl       | Input|              | |


this element implements the following [pattern](https://github.com/elasticrash/Angular2.leaflet.component/wiki/ng-content-for-popups-in-elements) for popup content  

examples

```html
<marker-element [lat]=52.65 [lon]=-1.15>
</marker-element>
```

```html
<marker-element [lat]=52.65 [lon]=-1.15 [mouseover]="'marker B'">
</marker-element>
```