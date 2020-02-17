The technologies used in Zeta are explained and classified below. _[German Version](https://github.com/Zeta-Project/zeta/wiki/Zeta-Technologien)_

* [(Ace/Brace)](https://github.com/Zeta-Project/zeta/wiki/Zeta-Technologys#ace-editor-brace)
* [Webpack](https://github.com/Zeta-Project/zeta/wiki/Zeta-Technologys#webpack)
* [Node.js](https://github.com/Zeta-Project/zeta/wiki/Zeta-Technologys#nodejs)
* [NPM](https://github.com/Zeta-Project/zeta/wiki/Zeta-Technologys#npm)
* [Yarn](https://github.com/Zeta-Project/zeta/wiki/Zeta-Technologys#Yarn)
* [Bower](https://github.com/Zeta-Project/zeta/wiki/Zeta-Technologys#Bower)
* [Polymer](https://github.com/Zeta-Project/zeta/wiki/Zeta-Technologys#Polymer)
* Docker

## Ace-Editor (Brace)
--TRANSLATE-- Ace (Ajax.org Cloud9 Editor) ist ein einbettbarer open source Code-Editor für JavaScript- und Web-Anwendungen, welcher neben einer Vielzahl von Features vor allem Autovervollständigung und Syntax Highlighting für über 100 Sprachen bietet. Brace ist dabei eine browserify kompatible Variante des Ace-Editors.
Im Zeta Projekt wird brace zur Definition der DSL’s im Zeta Code-Editor (DSL-Editor) verwendet. Aufgrund von Kompatibilitätsproblemen mit Webpack konnte hier nicht direkt der Ace-Editor verwendet werde.
## Webpack
--TRANSLATE-- Webpack ist ein Modul-Packer, der JavaScript-Dateien für die Nutzung im Browser zu einer oder wenigen Dateien (js-Bundles) bündelt. Mit entsprechenden Plug-ins können neben JavaScript-Dateien auch Elemente wie HTML,CSS oder SVG Dateien konvertiert werden. Die Standardbezeichnung der Konfigurationsdatei lautet webpack.config.js. Webpack erfordert allerdings die Installation von Node.js. Wichtig ist dabei zubeachten, dass es einen wesentlichen Unterschied zwischen Modul-Packern und Modul-Ladern. Während Module loader Werkzeuge Module erst zur Laufzeit laden, packen module packer die Module bevor sie im Browser geladen werden. Ähnliche Technologien sind Gulp, Grunt oder node-browserify.
## Node.js
--TRANSLATE-- Node.js ist kein Framework oder Bibliothek, sondern eine auf der JavaScript-Engine V8 basierende Server-Seitige Laufzeitumgebung. Node.js wird hauptsächlich zur Entwicklung von skalierbaren Netzwerkanwendungen eingesetzt. Durch Node.js wird ermöglicht Server-Seitig mit JavaScript zu entwickeln. Da JavaScript eine Ereignisgesteuerte Architektur vorgibt, is Node.js im Verhältnis zu vergleichbaren Technologien schlank und effizient.
* serverseitige Plattform zum Betrieb von Netzwerkanwendungen
* Event- und nicht Thread-basiert → ressourcenschonend
* bietet einen eignen Webserver, theoretisch auf Apache oder nginx zu verzichten
* verfügt über integrierte Module; über npm Module nachladen


## NPM
--TRANSLATE-- NPM ist ein Paketmanager zur Verwaltung von Modulen für node.js, so auch der Name (Node Package Manager). In den letzten Jahren hat sich NPM allerdings zu einem weit verbreiteten Standard in der JavaScript-Welt entwickelt. Das NPM Repository gilt mittlerweile laut Aussage von Node.js als weltweit größtes Ökosystem für OSS-Bibliotheken. Eine vergleichbare Technologie ist z.B. Maven, ein Paketmanager für Java.
## Yarn
->Bearbeiten<-
--TRANSLATE-- YARN (Yet Another Resource Negotiator) ist der Ressourcenverwalter von Hadoop 2.0. Dieser agiert ähnlich wie ein Betriebssystem für das Hadoop Cluster.
 
Wenn eine Applikation auf Hadoop gestartet wird, dann teilt dieser der Applikation die nötigen Ressourcen: CPU, RAM, Festplatten und Netzwerk zu und sagt wo diese ihre Prozesse starten darf.
 
Die Applikation wird dann von YARN überwacht und verwaltet bis sie beendet ist.

## Browserify
--TRANSLATE--
Browserify ist ein Open-Source-JavaScript-Tool, mit dem Entwickler Module im Node.js-Stil schreiben können, die zur Verwendung im Browser kompiliert werden. Mit Browserify können Sie require im Browser verwenden, genauso wie Sie es in Node verwenden würden.

## Es 6 modules
--TRANSLATE--
ES6 hilft Ihnen mit dem Konzept der Module. Ein Modul ist nichts anderes als ein Teil des in eine Datei geschriebenen JavaScript-Codes. ... Vereinfacht ausgedrückt, helfen Ihnen die Module, den Code in Ihr Modul zu schreiben und nur die Teile des Codes freizulegen, auf die andere Teile Ihres Codes zugreifen sollten.
## Zeta Silhouette
html5shiv und respond.js - für legacy Browsers (sollte entfernt werden, schlanker und übersichtlicher)

## Yarn
Ein alternativer Package Manager zu npm. Mit dem Package Manager Yarn haben Entwickler weiterhin Zugriff auf die npm-Registry, sollen aber gleichzeitig Pakete schneller installieren und Abhängigkeiten lückenlos über Maschinen oder sichere Offline-Umgebungen verwalten können. Yarn besitzt dabei dasselbe Featureset wie bestehende Workflows, soll aber eben schneller, sicherer und verlässlicher sein.

## Bower
Bower is a web based Package Manager and can manage components that contain HTML, CSS, JavaScript, fonts or image files. Bower doesn’t concatenate or minify code or do anything else - it just installs the right versions of the packages you need and their dependencies.

## Polymer

