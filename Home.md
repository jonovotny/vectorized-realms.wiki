[[https://raw.githubusercontent.com/jonovotny/vectorized-realms/main/images/vec-realms.svg|Vectorized Realms]]

A hobby project to create a vector map of Faerun (possibly extended to Toril) during the D&D 3.5e (~1376 DR).
My approach is to approximate the iconic drawing style of the [official 2001 map](http://web.archive.org/web/20160816135344/http://archive.wizards.com/dnd/images/wd_maps/FRposterLarge_150.jpg) using a combination of svg path generation scripts and filters and then apply them on an svg map, containing only the outlines of geographic regions.

Ideally this should have the following benefits:
* Simple Editing: Changing existing features of the map or adding new ones can be done in an SVG editor.
* High Quality Zoom: SVG enables creation of detail maps without getting pixelated results.
* Merging of Different Sources: Detail maps of specific maps exist and the vector format should aid in the combination of different map sources.
* GeoJson, TopoJson output: Vector data can be used in online map interfaces like [Open Layers](https://openlayers.org/)

## Forgotten Realms Map Styles

The first step is to recreate the drawing style of various map regions in svg format. A side objective here is to be efficient and use filters rather than additional geometry wherever possible, to keep the file-size small and the data close to geo/topoJson format.

This is a breakdown of the main region types we need to cover, with examples of the original map and the current svg style where available: 

### Ocean/Continental Shelf

  [[https://raw.githubusercontent.com/jonovotny/vectorized-realms/main/images/010-ocean.PNG|Ocean example]] A color gradient from light to darker blue with two plateaus based on distance, blue coastline.

  [[https://raw.githubusercontent.com/jonovotny/vectorized-realms/main/svg/010-shelf-filter.svg|Ocean svg]] [[https://raw.githubusercontent.com/jonovotny/vectorized-realms/main/svg/010-paths.svg|Ocean raw shapes]]

### Plain Land

  [[https://raw.githubusercontent.com/jonovotny/vectorized-realms/main/images/020-plains.PNG|Plains example]] Minor color variation between two light brown tones with dark brown dots randomly placed in the area.

  [[https://raw.githubusercontent.com/jonovotny/vectorized-realms/main/svg/020-plains-filter.svg|Plains svg]] [[https://raw.githubusercontent.com/jonovotny/vectorized-realms/main/svg/020-paths.svg|Ocean raw shapes]]

### Grassland

  Light green filter placed over plain land.

  [[https://raw.githubusercontent.com/jonovotny/vectorized-realms/main/images/030-grasslands.PNG|Grasslands example]]

### Forest/Jungle

  Brown winding outline followed by dark green band with many dot sprinkles. Filled with two varying light green tones and more sparse dots. (Jungle and forest use slightly different greens)

  [[https://raw.githubusercontent.com/jonovotny/vectorized-realms/main/images/040-forest.PNG|Forest example]]

  [[https://raw.githubusercontent.com/jonovotny/vectorized-realms/main/images/050-jungle.PNG|Jungle example]]

### Sandy/Rocky Desert

  Sharp color boundary, but very sparse outline reinforced by a narrow band of dots. Filled with dandom groups of dots of varying sizes. (Sandy/Rocky denoted by different yellow/brown tones)

  [[https://raw.githubusercontent.com/jonovotny/vectorized-realms/main/images/060-desert-sandy.PNG|Sandy desert example]]

  [[https://raw.githubusercontent.com/jonovotny/vectorized-realms/main/images/070-desert-rocky.PNG|Rocky desert example]]

### Barrens/Badlands

  Double outline with many breaks, otherwise similar to rocky desert with additional smalls hill markers.

  [[https://raw.githubusercontent.com/jonovotny/vectorized-realms/main/images/080-badlands.PNG|Badlands example]]

### Hill

  Round brown shapes with some shading to give a 3D impression, with radial lines along the flanks.

  [[https://raw.githubusercontent.com/jonovotny/vectorized-realms/main/images/090-hills.PNG|Hills example]]

### Cliff

  Narrow brown bands with a strong cliff line on one side and slightly distorted lines down the flank.

  [[https://raw.githubusercontent.com/jonovotny/vectorized-realms/main/images/100-cliff.PNG|Cliff example]]

### Marsh/Swamp

  [[https://raw.githubusercontent.com/jonovotny/vectorized-realms/main/images/110-marsh.PNG|Marsh example]]

  [[https://raw.githubusercontent.com/jonovotny/vectorized-realms/main/images/120-swamp.PNG|Swamp example]]

### Moor

  [[https://raw.githubusercontent.com/jonovotny/vectorized-realms/main/images/130-moor.PNG|Moor example]]

### Mountain/High Mountain/Volcano

  Brown area with a ridge line splitting it into two sides of shading. The darker side has continuous flank lines, while the brighter one has sparse short lines near the ridge and outlines.
  High mountains have white shading close to the ridge.

  [[https://raw.githubusercontent.com/jonovotny/vectorized-realms/main/images/140-mountain-low.PNG|Low Mountains example]]

  [[https://raw.githubusercontent.com/jonovotny/vectorized-realms/main/images/150-mountain-high.PNG|High Mountains example]]

  [[https://raw.githubusercontent.com/jonovotny/vectorized-realms/main/images/160-volcano.PNG|Volcano example]]

### Glaciers/Ice

  [[https://raw.githubusercontent.com/jonovotny/vectorized-realms/main/images/170-glacier.PNG|Glacier example]]

### Rivers/Lakes

  [[https://raw.githubusercontent.com/jonovotny/vectorized-realms/main/images/190-river.PNG|River example]]

