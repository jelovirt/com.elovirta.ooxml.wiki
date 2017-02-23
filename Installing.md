DITA to Word pluging is installed using standard [DITA-OT plug-in installation procedure](http://www.dita-ot.org/2.4/dev_ref/plugins-installing.html). Only latests stable version of DITA-OT is supported.

```shell
$ dita -install https://github.com/jelovirt/com.elovirta.ooxml/archive/master.zip
```
To support SVG image format, [Inkscape](https://inkscape.org/en/) must be installed locally. DITA to Word plug-in will attempt to find Inkscape from default installation path, but it can be manually configured using `inkscape.exec` property.

`$DITA_HOME/local.properties`:
```properties
inkscape.exec=/Applications/Inkscape.app/Contents/Resources/bin/inkscape
```