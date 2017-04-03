# ngx.leaflet.component

in SystemJs use the following configuration

```javascript
    transpiler: 'typescript',
    map: {
        'ngx.leaflet.components': 'ngx.leaflet.components',
    },
    packages: {
              'ngx.leaflet.components': {
        main: './index',
        defaultExtension: 'js',
        meta: {
          "format": "register"
        }
      }
    },
    "ts": {
        "main": "plugin.js"
      },
      "typescript": {
        "main": "typescript.js",
        "meta": {
          "lib/typescript.js": {
            "exports": "ts"
          }
        }
      }
```

I haven't tested it with other transpilers save for typescript, thats why I am including it on the SystemJs config

then on you app module include this

```javascript
import { CandTLeafletComponent  } from 'ngx.leaflet.components';
import { CandTLeafletService } from 'ngx.leaflet.components';
import { AppComponent } from './components/app.component';

@NgModule({
  imports: [... ],
  declarations: [..., CandTLeafletComponent],
  providers: [CandTLeafletService],
  bootstrap: [AppComponent]
})
```

Leaflet stylesheet is not included, so you need to add it yourself

Some basic documentation can be found both in the correct wiki and the following link
* [documentation](https://elasticrash.github.io/Angular.io.MapViewer/documentation/)

components and usage
* [leaf-element (map)](https://github.com/elasticrash/ngx.leaflet.component/wiki/leaf-element-(map))
* [attribution-control](https://github.com/elasticrash/ngx.leaflet.component/wiki/attribution-control)
* [scale-control](https://github.com/elasticrash/ngx.leaflet.component/wiki/scale-control)
* [zoom-control](https://github.com/elasticrash/ngx.leaflet.component/wiki/zoom-control)
* [layer-element](https://github.com/elasticrash/ngx.leaflet.component/wiki/layer-element)
* [marker-element](https://github.com/elasticrash/ngx.leaflet.component/wiki/marker-element)
* [circle-element](https://github.com/elasticrash/ngx.leaflet.component/wiki/circle-element)
* [circle-marker-element](https://github.com/elasticrash/ngx.leaflet.component/wiki/circle-marker-element)
* [polygon-element](https://github.com/elasticrash/ngx.leaflet.component/wiki/polygon-element)
* [polyline-element](https://github.com/elasticrash/ngx.leaflet.component/wiki/polyline-element)
* [leaflet-group](https://github.com/elasticrash/ngx.leaflet.component/wiki/leaflet-group)
* [popup-element](https://github.com/elasticrash/ngx.leaflet.component/wiki/popup-element)
