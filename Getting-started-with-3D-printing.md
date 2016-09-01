# 3D-Printing for Programmers
draft of 20160901 presentation by Jade Vinson at Recurse Center Art Night


## Start something printing, because it takes time
* On a Makerbot Replicator 2 (circa 2012)
* Basically an extremely precise hot-glue gun
* The plastic is "poly-lactic acid", or PLA.  Comes on spools for roughly $20/pound, and a pound goes a long way.
* Either the penny trap, or paper boats, or snowflake
* If penny trap, enlist someone to alert us exactly half-way through



## Basic workflow
* Use the design software of your choice (eg OpenSCAD, Blender, TinkerCAD, or FreeCAD) to generate STL.
* STL: List the vertices of each triangle and its normal vector.  The shape must be air-tight, with an
  inside and an outside
* Printer-specific software to compile STL to machine code; or upload/send to a vendor (Shapeways, or a jeweler)
  who will print from STL.  For this printer, we use 'MakerBot Desktop' to compile to '.x3g' files.



## Generating STL

There are many software design tools available.  Overview: http://www.shapeways.com/creator/tools

Turns out 'Preview' on a Mac will display STL files and let you rotate them.

### Open source design tools:

[OpenSCAD](http://www.openscad.org/) 
OpenSCAD - write scripts that can start with primitives (sphere, box) and programmatically increase complexity by copy/paste/extrude/iterate.  Run script to generate STL.  Snowflake example.  Totally reproducible, git-able.  However, scripting language is not a standard language I recognize.  Zero capability for hand tweaking.

[Blender](https://www.blender.org/)  - 3d sculpting, 3d rendering and animation.  Very heavy and full featured, also can use for rendering CGI movies and 3d animation.  Allows scripting with Python (though I haven't gotten a hello-world yet).


### Non-open source tools for design

[TinkerCAD](https://www.tinkercad.com/) - online design tool.  Probably the fastest "time to hello world".  The free version designed to pull you into the AutoDesk 123D ecosystem.

[Sketchup](http://www.sketchup.com/) - Very popular design tool.  Used for architectural, carpentry

Sculptris - 3d sculpting, the free version of 'ZBrush'

Rhinocerous - no free version, but there is a 30d trial, most similar to Blender.


### Example: Build a snowflake in OpenSCAD

* Based on prior experience, OpenSCAD is the tool for which I can best provide advice.

* Scripting language is not something I recognize from another context.

```
// Example snowflake.scad
h=2.5;

for (i=[0:5]) {
rotate(a=60*i, v=[0,0,1]) biarm();
}

module biarm() {
  arm();
  scale([1,-1,1]) arm();
}

module arm() {
cube([30,1.5,h]);
translate([10,0,0])  rotate(a=60,v=[0,0,1]) cube([12,2,h]);
translate([20,0,0])  rotate(a=60,v=[0,0,1]) cube([10,2,h]);
translate([21,4,0])  cube([7,1,h]);
translate([22,5,0])  rotate(a=120,v=[0,0,1]) cube([6,1,h]);
}
```

### Design Exercises

* Make a similar snowflake using a design tool other than OpenSCAD (particularly Blender, which I'd like to learn).

* Read the [specification](https://en.wikipedia.org/wiki/STL_(file_format)) for STL.  Using the programming language of your choice, develop helper functions and generate raw STL for a simple shape such as a dodecahedron.

* Design some new shape using design tool of your choice.

* Help me set up a wiki/github to reside with Recurse, with this talk and the snowflake design as initial content, so that Recursers can add new designs and content.


## Printing on MakerBot


### Compiling to machine language for MakerBot

* Download [MakerBot Desktop](http://www.makerbot.com/desktop).

* Open it.  Under devices, select 'MakerBot Replicator 2'.  Import your STL, maybe resize, place on the platform.  OK to print multiple objects simultaneously.

* Main constraints for what is 'printable' are a) whether it has unsupported overhangs, and whether there is a stable enough flat base at the bottom so it sticks to the platform.

* Decisions whether to use rafts or struts.  I find its best to design so these are not needed, but sometimes unavoidable.  Also choose quality of print and wall thickness.


### Physically printing on MakerBot

* SAFETY RULE 1: Do not reach in unless the platform is fully lowered and motionless.

* SAFETY RULE 2: Do not touch the hot nozzle from which melted plastic is extruded.

* Transfer to SD card (not SDHC, you want an old one <=2GB), then select and print it.  I think there's also a way to print via USB cable, but your computer would have to remain connected to printer for entire print.

* Sometimes a model will fail to stick to base and make a mess; or stick but be hard to pry off.  No perfect solution, but blue painters tape helps.




## Types of Printers and Applications

There is a wide variety of printing techniques/ processes, with very different characteristics of what does or does not print well (e.g. extrusion printers all have issues with needing a stable base and having to avoid unsupported overhangs).

### Hobbyist/Consumer/Professional printers

Extrusion - The hot-glue-gun approach.  Avaiable for a few hundred to few thousand dollars.  MakerBot is the most popular manufacturer, at high end out-of-the-box end of the spectrum, but there are several competing models.  Also LOTS of DIY kits and instructions for building extrusion printers.

Stereolithography - Start with a liquid resin and use UV light to selectively harden/cure parts of it, layer by layer.  [FormLabs](http://formlabs.com/) is the dominant manufacturer, about $3500.  Much higher quality.  Several choices for material properties by using different resins (plastic/tough/flexible/dental/casting wax).  Higher barrier to entry, so there really are not many DIY or low-end stereolithography printers.  


### Commercial Printers/Processes

Shapeways is the market leader in contract printing, very easy to get started and choose from many printing processes.  They automatically run design checks, so if they commit to printing then it will probably work.  If you find yourself "scaling up", either in number of total or unique prints, particularly if you stay in one material, you can probably find cheaper/faster vendors locally or even buy a machine or timeshare in one.

See [ShapeWays Materials](http://www.shapeways.com/materials/) for an overview of available materials.  Walk through their web page briefly.  A few notable:

* Selective Laser Sintering (SLS) - finely powdered nylon heated to just below melting point, and one very thin layer at a time is deposited.  With each layer, a laser applies additional heat to the selected areas to sinter or fuse them together.  Result is lightweight, detailed, fairly flexible and strong model that is buried inside nylon sand, and theres a cleanup process to dig it out and clean it up.  Takes a single dye color very well.  There are almost no restrictions on geometry, even intricate interlocking structures are fine, so this should be your go-to material for many applications, because you don't have to wonder "will it print".  Paradigm shift of thinking, e.g. literally print a 'bag of parts'.  ShapeWays calls this "Strong and Flexible Plastic".

* Casting Wax, either the wax itself, or cast into a metal such as brass, silver, gold, or platinum.

* Full Color Sandstone - only good option right now for full-color prints.  But heavy and fragile.

* Steel

* Porcelain


Read the material guides for outright restrictions and softer guidelines for what prints well (e.g for extrusion printers the base and overhangs are the big issues), and the pricing guides.  Example of Cofactor printing multiple earrings at once.


### Applications

* Some overlap of applications with CNC/milling machines or laser cutting.

* Prototyping - for architecture, design of physical objects

* Education

* Fashion

* One of a kind manufacturing - custom jewelry (print casting cax), dental fixtures (InvisAlign, or drill guides)

* Mild customizability - eg an iPhone case with your name carved in it.

* Printing spare parts or mounting brackets - simplifies inventory + shipping, out of stock is no problem (e.g. Space Station)

* Limited run manufacturing - eg for Cofactor, or turbine blades

* Tricky internal structures that cannot be manufactured in any other way

* Reproducibility, versioning 



## Community

* ShapeWays shops + models ready to order

* Thingiverse - you can post or download STL files

* The whole 'Maker' movement, overlap with community outreach.  Maker Faire's.  Lots of Meetups in NYC.

* For mathematical art, coferences at Bridges, Museum of Mathematics, or Gathering for Gardner.  

* Some of my favorite artists: [Bathsheba](https://www.bathsheba.com/), [Henry Segerman](http://www.shapeways.com/shops/henryseg), [George Hart](http://www.georgehart.com/)

* Upcoming events of interest: [Henry Segerman talk at MoMath Oct 5](https://in.momath.org/civicrm/event/info?id=732&reset=1) and [Monthly Shapeways Factory Tour Oct 12](http://www.meetup.com/Shapeways/)
