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

## License

Copyright © 2025 Christian Poulter <devel(at)poulter.de>

The OpenEMS Addons are released under the GNU AFFERO GENERAL PUBLIC LICENSE Version 3 license, for more information, check the LICENSE file.

It makes use of third party libraries, for more information check the LICENSE-3RD-PARTY file.

It is intended to be run in an [OpenEMS instance](https://github.com/OpenEMS/openems "OpenEMS instance"), licenses can be found at [https://github.com/OpenEMS/openems/blob/develop/LICENSE-EPL-2.0](https://github.com/OpenEMS/openems/blob/develop/LICENSE-EPL-2.0 "https://github.com/OpenEMS/openems/blob/develop/LICENSE-EPL-2.0")
