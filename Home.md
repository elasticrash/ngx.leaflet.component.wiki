# Angular2.leaflet.component

_1/10/2016_

1.1.0 release. There is nothing new in this release except for leaflet-group element. But everything is far more stable than before

_22/10/2016_

Bare in mind that I just started developing this and I don't have much time to plan things ahead
mainly due to not enough free time, so I am making changes as I go

in SystemJs use the following configuration

```javascript
    transpiler: 'typescript',
    map: {
        'angular2.leaflet.components': 'npm:angular2.leaflet.components',
    },
    packages: {
              'angular2.leaflet.components': {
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
import { CandTLeafletComponent  } from 'angular2.leaflet.components';
import { AppComponent } from './components/app.component';

@NgModule({
  imports: [... ],
  declarations: [..., CandTLeafletComponent],
  bootstrap: [AppComponent]
})
```

Leaflet stylesheet is not included, so you need to add it yourself

components and usage
* [leaf-element (map)](https://github.com/elasticrash/Angular2.leaflet.component/wiki/leaf-element-(map))
* [layer-element](https://github.com/elasticrash/Angular2.leaflet.component/wiki/layer-element)
* [marker-element](https://github.com/elasticrash/Angular2.leaflet.component/wiki/marker-element)
* [circle-element](https://github.com/elasticrash/Angular2.leaflet.component/wiki/circle-element)
* [polygon-element](https://github.com/elasticrash/Angular2.leaflet.component/wiki/polygon-element)
* [polyline-element](https://github.com/elasticrash/Angular2.leaflet.component/wiki/polyline-element)
* [leaflet-group](https://github.com/elasticrash/Angular2.leaflet.component/wiki/leaflet-group)
