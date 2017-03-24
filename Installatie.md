# Installatie

## 1. Repo clonen
1. Clone de Git-repo naar je computer
2. Open de command line en navigeer naar de zojuist door je Git client aangemaakte map.
3. Voer het volgende commando uit `npm install`
4. Voer vervolgens het volgende commando uit `cordova prepare`
6. Nu zou je met `ionic serve` het project moeten kunnen runnen in je browser.

## 2. Plugins installeren
1. Open de command line en navigeer naar de projectmap.
2. Voor Cordova plugins, ga door naar stap 3. Voor bower plugins, ga door naar stap 5.
### Cordova plugin
3. Voer het commando `cordova plugin add npm i cordova-plugin-camera --save` uit. 
4. Kijk in `config.xml` of de plugin ook daadwerkelijk is toegevoegd.
### Bower plugin
5. Voer het commando `bower install ngCordova --save` uit. Vergeet niet `--save` toe te voegen, anders kan iemand anders die de repo cloned niet met de app aan de slag!
6. Kijk in `bower.json` of de plugin ook daadwerkelijk is toegevoegd.
7. Voeg de plugin ook toe in `index.html` en in `app.js`.
> **Voorbeeld bij ngCordova**<br />
> `bower install ngCordova --save`<br />
> In `bower.json` is ngCordova toegevoegd aan de dependenties.<br />
> Aan `index.html` voeg je `<script src="lib/ngCordova/dist/ng-cordova.js"></script>` toe.<br />
> In `app.js` voeg je `ngCordova` toe aan `app.module('zonnebloem', ['ionic', 'ngCordova', ...]`.