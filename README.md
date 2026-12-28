# openems-addons
Christian's OpenEMS Addons

[https://github.com/chpoulter/openems-addons](https://github.com/chpoulter/openems-addons "https://github.com/chpoulter/openems-addons")

NOTICE: backend project was disabled as I do not run a backend anymore and lack time and ability to support it.

## Build

Just build with maven clean package and you'll get some jar files that can be added to the felix load folder.

## Update dependencies

```
mvn versions:display-dependency-updates
```

## extra commands

OWASP check:

```
mvn -P security verify
```

License check:

```
mvn -P license validate
```

License 3-party:

```
mvn -P license generate-resources
```

## Deploy into OpenEMS

Currently I use Option 1 because the OpenEMS component manager acts strange when using option 2. 

### Option 1

Just inject the addon jars into the OpenEMS jar. Create this directory structure

target/openems-edge.jar<br>
target/jar/my-extra-component-1.jar<br>
target/jar/my-extra-component-2.jar<br>

```
cd target
jar xf openems-edge.jar launcher.properties 
BUNDLES=$(find jar -maxdepth 1 -name "*.jar" | sort | paste -sd, -)
sed -i'' "s|^launch.bundles=\(.*\)|launch.bundles=\1,$BUNDLES|" launcher.properties
jar uf openems-edge.jar launcher.properties jar/*.jar
```

### Option 2

Add addon jars into load folder. Felix will read any jar from that folder additionally.
In the destination create following directory structure:

openems/openems-edge.jar<br>
openems/load/my-extra-component-1.jar<br>
openems/load/my-extra-component-2.jar<br>

Maybe you'll need -Dfelix.fileinstall.dir=openems/load 

## License

Copyright © 2025 Christian Poulter <devel(at)poulter.de>

The OpenEMS Addons are released under the GNU AFFERO GENERAL PUBLIC LICENSE Version 3 license, for more information, check the LICENSE file.

It makes use of third party libraries, for more information check the LICENSE-3RD-PARTY file.

It is intended to be run in an [OpenEMS instance](https://github.com/OpenEMS/openems "OpenEMS instance"), licenses can be found at [https://github.com/OpenEMS/openems/blob/develop/LICENSE-EPL-2.0](https://github.com/OpenEMS/openems/blob/develop/LICENSE-EPL-2.0 "https://github.com/OpenEMS/openems/blob/develop/LICENSE-EPL-2.0")
