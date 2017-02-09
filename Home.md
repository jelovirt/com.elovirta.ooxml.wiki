Welcome to the com.elovirta.ooxml wiki!

# Convert SVG images to EMF images on-the-fly

Define the path to the Inkscape executable in the `inkscape.exec` property.

**Example 1 - Set the property in an Ant build file**
```xml
<property name="inkscape.exec" value="C:\\Program Files\\Inkscape\\inkscape.exe"/>
```

**Example 2 - Set the property when calling the `dita` command**
```
dita --input mymap.ditamap --format docx --inkscape.exec=C:\\Program Files\\Inkscape\\inkscape.exe
```