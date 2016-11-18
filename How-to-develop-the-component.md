git clone https://github.com/elasticrash/Angular.io.MapViewer.git

git clone https://github.com/elasticrash/Angular2.leaflet.component.git

```npm install`` on both of them

then

on Angular2.leaflet.component project do ```npm link```

on Angular.io.MapViewer.git project do ```npm link angular2.leaflet.components```

and ```npm start```

now the component library is always synced with the test app, so any changes you do are immediately reflected on the test app. But don't forget to run ```tsc``` after every change


info
The obvious things that I am not stating is that you need the following

typescript ```npm install -g typescript```

the typescript compiler ```npm install -g tsc``` 

and the typings ```npm install typings``` 