This is the map element

For the time this component supports only one map per page

Optional parameters and predefined values


| parameters    | default values| 
| ------------- |:-------------:|
| lat           | 52.6          |
| lon           | -1.1          | 
| zoom          | 12            | 
| minZoom       | 4             | 
| maxZoom       | 19            | 
| layerControl  | false         | 

examples

minimal syntax
```html
<leaf-element>
</leaf-element>
```

set some more options
```html
<leaf-element [lat]=40 [lon]=-72 [zoom]=10 [minZoom]=2 [maxZoom]=25>
</leaf-element>
```

set layerController
```html
<leaf-element [zoom]=11 [layerControl]=true>
</leaf-element>
```