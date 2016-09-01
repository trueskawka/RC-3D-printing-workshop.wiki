# How to make a 3D origami paper boat earrings

## Intro

In this tutorial we are using OpenSCAD to create a simple origami paper boat project.

### Analysis of the model

A paper boat is a simple origami model that has two perpendicular symmetries. That means the base shape is three triangles for each quarter of the boat (it will become clearer during the step-by-step). All we need then is a quarter of the boat, which will be then transformed to create half and the whole boat, and a circle at the top to connect the earring hook.

### Prerequisites

You only need to install [OpenSCAD](http://www.openscad.org/) and open a new file.

## The inner triangle

First we need three base points for our inner triangle, at which we will create little spheres.

```
r = 0.7;

a = [0,0,15];
b = [12,0,0];
c = [0,-3,0];

module arm() {
    translate(a) sphere(r, $fn=fineness);
    translate(b) sphere(r, $fn=fineness);
    translate(c) sphere(r, $fn=fineness);
}

arm();
```

![first print screen](https://dl.dropboxusercontent.com/u/56085440/paper_boat/paper_boat_1.png)

Then we just need to connect them and fill the triangle.

```
r = 0.7;

a = [0,0,15];
b = [12,0,0];
c = [0,-3,0];

module arm() {
    translate(a) sphere(r, $fn=fineness);
    translate(b) sphere(r, $fn=fineness);
    translate(c) sphere(r, $fn=fineness);
}

hull() {
    arm();
}
```

![second print screen](https://dl.dropboxusercontent.com/u/56085440/paper_boat/paper_boat_2.png)
![third print screen](https://dl.dropboxusercontent.com/u/56085440/paper_boat/paper_boat_3.png)

## Scaling

In order to have a full boat, we need to have a mirror image of our quarter boat, for which we can use scaling.

```
r = 0.7;

a = [0,0,15];
b = [12,0,0];
c = [0,-3,0];

module arm() {
    hull() {
        translate(a) sphere(r, $fn=fineness);
        translate(b) sphere(r, $fn=fineness);
        translate(c) sphere(r, $fn=fineness);
    }
}

module biarm() {
    arm();
    scale([1,-1,1]) arm();
}

biarm();
```

![fourth print screen](https://dl.dropboxusercontent.com/u/56085440/paper_boat/paper_boat_4.png)

And then we can scale the half-boat into a full one.

```
r = 0.7;

a = [0,0,15];
b = [12,0,0];
c = [0,-3,0];

module arm() {
    hull() {
        translate(a) sphere(r, $fn=fineness);
        translate(b) sphere(r, $fn=fineness);
        translate(c) sphere(r, $fn=fineness);
    }
}

module biarm() {
    arm();
    scale([1,-1,1]) arm();
}

module fourarm() {
    biarm();
    scale([-1,1,1]) biarm();
}

fourarm();
```

![fifth print screen](https://dl.dropboxusercontent.com/u/56085440/paper_boat/paper_boat_5.png)

![sixth print screen](https://dl.dropboxusercontent.com/u/56085440/paper_boat/paper_boat_6.png)

## The lower outer triangle

In order to create a lower outer triangle, we need to add another point `d` to our design and connect `b` and `c` to it.

```
r = 0.7;

a = [0,0,15];
b = [12,0,0];
c = [0,-3,0];
d = [0,-5,5];

module face(A,B,C) {
    hull() {
        translate(A) sphere(r, $fn=fineness);
        translate(B) sphere(r, $fn=fineness);
        translate(C) sphere(r, $fn=fineness);
    }    
}

module arm() {
    face(a,b,c);
    face(b,c,d);
}

module biarm() {
    arm();
    scale([1,-1,1]) arm();
}

module fourarm() {
    biarm();
    scale([-1,1,1]) biarm();
}

fourarm();
```

![seventh print screen](https://dl.dropboxusercontent.com/u/56085440/paper_boat/paper_boat_7.png)
![eighth print screen](https://dl.dropboxusercontent.com/u/56085440/paper_boat/paper_boat_8.png)

## The upper outer triangle

And to finish the boat we need one more point for the upper outer triangle.

```
r = 0.7;

a = [0,0,15];
b = [12,0,0];
c = [0,-3,0];
d = [0,-5,5];
e = [19,0,12];

module face(A,B,C) {
    hull() {
        translate(A) sphere(r, $fn=fineness);
        translate(B) sphere(r, $fn=fineness);
        translate(C) sphere(r, $fn=fineness);
    }    
}

module arm() {
    face(a,b,c);
    face(b,c,d);
    face(d,b,e);
}

module biarm() {
    arm();
    scale([1,-1,1]) arm();
}

module fourarm() {
    biarm();
    scale([-1,1,1]) biarm();
}

fourarm();
```

![ninth print screen](https://dl.dropboxusercontent.com/u/56085440/paper_boat/paper_boat_9.png)
![tenth print screen](https://dl.dropboxusercontent.com/u/56085440/paper_boat/paper_boat_10.png)

## Circle for the hook

To connect a hook to the earring, we need to add a circle on top of the boat.

```
r = 0.7;

a = [0,0,15];
b = [12,0,0];
c = [0,-3,0];
d = [0,-5,5];
e = [19,0,12];

rframe = 0.6;
Rloop = 1.5;

module face(A,B,C) {
    hull() {
        translate(A) sphere(r, $fn=fineness);
        translate(B) sphere(r, $fn=fineness);
        translate(C) sphere(r, $fn=fineness);
    }    
}

module arm() {
    face(a,b,c);
    face(b,c,d);
    face(d,b,e);
}

module biarm() {
    arm();
    scale([1,-1,1]) arm();
}

module fourarm() {
    biarm();
    scale([-1,1,1]) biarm();
}

module hookloop() {
    rotate_extrude(convexity = 4,$fn=fineness)
    translate([Rloop, 0, 0])
    circle(r = rframe, $fn = fineness);
}

translate([0,0,16.5]) rotate(a=90, v=[1,0,0]) hookloop();

fourarm();
```

![eleventh print screen](https://dl.dropboxusercontent.com/u/56085440/paper_boat/paper_boat_11.png)

# Final touches

## Fineness

For a sleeker design we can play with fineness.

```
r = 0.7;

a = [0,0,15];
b = [12,0,0];
c = [0,-3,0];
d = [0,-5,5];
e = [19,0,12];

rframe = 0.6;
Rloop = 1.5;

fineness = 20;

module face(A,B,C) {
    hull() {
        translate(A) sphere(r, $fn=fineness);
        translate(B) sphere(r, $fn=fineness);
        translate(C) sphere(r, $fn=fineness);
    }    
}

module arm() {
    face(a,b,c);
    face(b,c,d);
    face(d,b,e);
}

module biarm() {
    arm();
    scale([1,-1,1]) arm();
}

module fourarm() {
    biarm();
    scale([-1,1,1]) biarm();
}

module hookloop() {
    rotate_extrude(convexity = 4,$fn=fineness)
    translate([Rloop, 0, 0])
    circle(r = rframe, $fn = fineness);
}

translate([0,0,16.5]) rotate(a=90, v=[1,0,0]) hookloop();

fourarm();
```

![twelfth print screen](https://dl.dropboxusercontent.com/u/56085440/paper_boat/paper_boat_12.png)

## Sturdier base

Our model base may not be stable enough for the printing, as it's a bit rounded.

![thirteenth print screen](https://dl.dropboxusercontent.com/u/56085440/paper_boat/paper_boat_13.png)

For a better printing base, we can cut a bit of the boat at the bottom.

```
r = 0.7;

a = [0,0,15];
b = [12,0,0];
c = [0,-3,0];
d = [0,-5,5];
e = [19,0,12];

rframe = 0.6;
Rloop = 1.5;

fineness = 20;

module face(A,B,C) {
    hull() {
        translate(A) sphere(r, $fn=fineness);
        translate(B) sphere(r, $fn=fineness);
        translate(C) sphere(r, $fn=fineness);
    }    
}

module arm() {
    face(a,b,c);
    face(b,c,d);
    face(d,b,e);
}

module biarm() {
    arm();
    scale([1,-1,1]) arm();
}

module fourarm() {
    biarm();
    scale([-1,1,1]) biarm();
}

module hookloop() {
    rotate_extrude(convexity = 4,$fn=fineness)
    translate([Rloop, 0, 0])
    circle(r = rframe, $fn = fineness);
}

translate([0,0,16.5]) rotate(a=90, v=[1,0,0]) hookloop();

intersection() {
    fourarm();
    translate([-50,-50,-0.5]) cube([100,100,100]);
}
```

![fourteenth print screen](https://dl.dropboxusercontent.com/u/56085440/paper_boat/paper_boat_14.png)

## Printing

After saving our design and exporting it as STL, we can upload it to a SD card via the MakerBot app. Printing should take about 10 minutes.

## Further tweaks

We've played a little bit with the design, the tweaked variables make it a little bit broader at the base and thins the layers.

```
r = 0.55;

a = [0,0,15];
b = [12,0,0];
c = [0,-5,0];
d = [0,-8,4];
e = [19,0,13.5];

rframe = 0.6;
Rloop = 1.5;

fineness = 20;
```

Go have some more fun with it!