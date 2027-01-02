---
layout: post
title: Pen Plotter
tags: hardware, arduino, electronics
image:
  path: /blog/img/2026-06-02-lights-rectangle/thumb_sm.gif
---

some demo video of the system

Helpful links

- [My fork of GRBL that uses a 9g servo as the Z axis with continuous motion](https://github.com/starmaid/grbl-servo)
- upload servo test file so people can try it

## The Idea

Obviously I want to own every tool that exists. Several years ago, two things happened. I [gave up on a radial pen plotter in 2021]({% link /blog/_posts/2022-01-01-robot-arm.md %}) and [wanted to use a router table on materials it wasn't meant for in 2022]({% link /blog/_posts/2022-08-29-2022-art.md %}).

I also spent some time in 2022 fixing QL's [MPCNC](https://docs.v1e.com/mpcnc/intro/) as it had seen better days and many printed parts needed to be remade. My original goal was to fix theirs, and then go up to San Francisco every time I wanted to use it. This did not work for obvious reasons, this project is 10s of hours long and it takes an hour to get each way. Not to mention the things you put on a router table are usually big, and I hate driving up there.

I shelved the idea of a router table as impossible given my current circumstances. Its too big and dirty for the middle of my living room or on top of my dining room table, and I don't have a garage or anything. I had access to a laser in walking distance at SRI which was nice, but after being laid off I didn't have that anymore.

At Open Sauce 2025, I saw something special - the [V1 Engineering booth was displaying their ZenXY v2 design](https://docs.v1e.com/zenxy/zen2/), a CoreXY Gantry with a magnet meant to be mounted to the underside of a table. The construction was incredibly cheap and simple, using conduit pipes for the main body just like the MPCNC - but this time, it was much lower-profile and smaller. It also didn't have a Z-axis, which reduced complexity significantly.

Leading up to the convention, I was using both SRI and QL's lasers to cut parts for my [hockey robot which had its debut that same day]({% link /blog/_posts/2025-07-20-hockey-robot.md %}). But I wanted a mill or router to cut polycarbonate or Delrin, neither of which are safe on the laser.

The present things in front of me, combined with my ideas on pen plotters from 3 years ago, resulted in a realization:

*I could use a large pen plotter combined with a handheld jigsaw and a drill to do the same job as a router.*

And the ZenXY was a perfect platform for a large size pen plotter.

## Construction

### Prior art

- [AxiDraw](https://shop.evilmadscientist.com/846#) uses two vertical linear bearings and a 9g servo to move a platform up and down. Configurable pen angle.
- [Voron add-on](https://github.com/gsasha/voron_plotter_mod) has a linear rail with springs, which is in addition to the full z axis on the machine.
- [Cricut machines](https://www.ebay.com/itm/324134894253) use a brushed motor and a force sensor or a solenoid to determine how hard they are pushing into a surface.
- [This plotter by PrintForge2 on Thingiverse](https://www.thingiverse.com/thing:6857012) uses a stepper for the vertical motion and then a 9g servo for gripping the pen, which allows it to change colors as part of the routine
- [This plotter by Dejan on HowToMechatronics](https://howtomechatronics.com/projects/diy-pen-plotter-with-automatic-tool-changer-cnc-drawing-machine/) uses a simpler mechanism for the servo gripper.

An honorable mention is actually something that just got uploaded while I was writing this post (months after making the pen plotter) and also happened to be something I MISSED AT OPEN SAUCE somehow. I wonder where their booth was?? To be fair, I was also running a booth so was very distracted. This also features a spring-loaded pen holder, a PASSIVE pen changer, and a really rigid small design. Its very elegant. 

{% include youtube_embed.html id="ThNfkjukMvU" %}

Lets look at some notable features and determine what options we have:

- Motion
  - Roller bearings on conduit
  - Roller bearings on extrusion
  - Linear bearings on shafts
  - Linear rails
- Work Holding
  - Through-bottom
  - Bed
- Types of pens to hold
  - Plain ballpoint pens
  - Only the ink cartridge of the ballpoint pen
  - Felt-tip (fine)
  - Felt-tip (sharpie)
  - Posca Acrylic pens
  - Blackboard Chalk
  - Sidewalk Chalk
- Tool-changing
  - (none, manual effort required to change pen)
  - Pen gripping
  - Active fixture
  - Passive fixture
  - My idea: Z-axis is also fixture (unloading by going past a Z value)
- Z Axis drive
  - Stepper on entire gantry
  - Stepper on end of tool
  - Solenoid
  - Brushed with mandatory sensor
  - Servo
- Z Axis force compensation
  - Springs
  - Force sensor
- Tool Orientation
  - Fixed vertical
  - Manually adjust angle in one axis

### Choosing a Design

Now that I knew more about how plotters work, I could pick a design. 

**SIZE**: I decided to size the working area for a sheet of [dollar tree foam board](https://www.dollartree.com/readi-board-white-foam-boards/809955) aka the greatest prototyping material ever invented. I think i rounded up to the nearest foot so I decided on a 24 by 36 inch working area. I think I rounded up again when cutting the conduit, so I ended up with a working area of

MEASURE THE WORKING AREA

**MOTION**: Because I want such a large machine, it would have to be roller bearings on conduit or extrusion. The ZenXY design is still optimal, plus I wanted to do that anyway. 

**WORK HOLDING**: I decided to build an open frame, rather than a solid bed surface. This would allow me to write on static surfaces like floors, walls, sidewalks, and other things too large to fit in a machine. This isn't something I've really taken advantage of yet, but its cool.

**TYPE OF PEN**: I wanted to hold ballpoint pens, [POSCA Paint Markers](https://www.unibrands.co/collections/posca), and chalk. I decided to rule out the fat sidewalk chalk for now, but I bought a pack of blackboard chalk that is roughly the same diameter as a pen.

**TOOL CHANGING**: I wanted to try a design that wasn't fully automated, but was not finnicky. This was where an idea to use the Z axis as a way to load in a carriage that had the pen pre-mounted with a specific offset, and also allowed tons of variance in the method of mounting the pen in the holder, as long as they were compatible on the Z-interface.

**Z-AXIS DRIVE**: I would still need a small Z axis - just enough travel for lifting and lowering the marking device. If I was going to use a full stepper motor I would just use the MPCNC design. So I needed to design a mechanism for the end effector. 

I wanted to travel down past the bottom of the frame, and up to above the frame itself. I was using pieces of wood that were about 0.75 inch thick, so almost 2 inches of travel was going to be necessary. Looking at all the designs I saw on the internet, this is very excessive for a pen plotter, which usually has a tiny amount of travel. 

I decided to not do any force sensing or tool angling for now. These were definitely something that would require more effort.

### Implementation

#### August 2025

This actually happened in two phases - I built the ZenXY gantry and frame at the tail end of my Unemployment Arc in 2025. I then leaned it against a shelf in my dining room and didn't touch it for a year, because I started a new job and it took a bunch of effort!

![pictures of the frame built]()

#### July 2026

Summer 2026 was incredibly busy - Europe trip, conventions, parties, and Lucy moving in - and I wanted to do something for upcoming Open Sauce to show off if we had extra table space, as the Bot Hockey teams were each getting a full-size table (supposedly). The urgency coupled with the exhaustion combined into a nasty case of...I'll call it "Engineer's Block" because it felt exactly the same as artists block. The majority of the work done on this was in fits of manic energy late at night on weekdays. I was not thinking clearly enough to apply the engineering process, I was really just vibing it out (not in the AI sense). 

For the tool holder, I couldn't think of an elegant solution, so I made a quick and dirty one. This would be a gear rack and some M3 bolts that just press the pen into an angled fixture.

There was a weird coincidence here that around this time, I learned that you can trick a 9g servo into doing continuous motion if you send bad PWM to it, and I was intrigued with how this could be used to make really cheap but cool motion controls. 

Nevertheless, I also couldn't think of an elegant way to attach my Z axis to the existing ZenXY gantry and wasn't in the mood to actually open, redesign, and print out a new entire gantry based on the original open-source one, so I just made mine with a flat surface on one side, hot glued it, and added zipties because hot glue isn't that great. I was trying to not let perfect be the enemy of done.

## Control

The build guide checks to see if you have a 3D Printer main board laying around, which I didn't at the time. 

So, I already have an Arduino Uno and 2x stepper drivers + 1x servo output: The control board from my drawing arm from 5 years ago! I kept the electronics in a box after disassembling the arm and table, and it was all ready to go. 

I don't have an extra 3d printer main board. that would also be overkill. I have plenty of arduino uno boards though, which would be exactly as much horsepower as i would need.

there are existing servo forks of grbl. list them

I made my own fork.

This involved learning about the pwm registers. this was cool.

After using it for a while, I've learned that the ABORT command does not play well with my z axis mods.

it worked pretty well. I will need a second pass on the physical pen holding mechanism

I also was using my own motor driver board. This was kindof annoying. I bought a cnc shield since theyre so cheap

I need a better power solution, and [usb power delivery]() sounds like a good option, so i can run it from the wall with any connector or i can run it off a power bank if necessary.

## Software

## Future Improvements

