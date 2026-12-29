---
layout: post
title: Pen Plotter
tags: hardware, arduino, electronics
image:
  path: /blog/img/2026-06-02-lights-rectangle/thumb_sm.gif
---

some demo video of the system

## The Idea

Obviously I want to own every tool that exists. Several years ago, two things happened. I [gave up on a radial pen plotter in 2021]({% link /blog/_posts/2022-01-01-robot-arm.md %}) and [wanted to use a router table on materials it wasn't meant for in 2022]({% link /blog/_posts/2022-08-29-2022-art.md %}).

I also spent some time in 2022 fixing QL's [MPCNC](https://docs.v1e.com/mpcnc/intro/) as it had seen better days and many printed parts needed to be remade. My original goal was to fix theirs, and then go up to San Francisco every time I wanted to use it. This did not work for obvious reasons, this project is 10s of hours long and it takes an hour to get each way. Not to mention the things you put on a router table are usually big, and I hate driving up there.

I shelved the idea of a router table as impossible given my current circumstances. Its too big and dirty for the middle of my living room or on top of my dining room table, and I don't have a garage or anything. I had access to a laser in walking distance at SRI which was nice, but after being laid off I didn't have that anymore.

At Open Sauce 2025, I saw something special - the [V1 Engineering booth was displaying their ZenXY v2 design](https://docs.v1e.com/zenxy/zen2/), a CoreXY Gantry with a magnet meant to be mounted to the underside of a table. The construction was incredibly cheap and simple, using conduit pipes for the main body just like the MPCNC - but this time, it was much lower-profile and smaller. It also didn't have a Z-axis, which reduced complexity significantly.

Leading up to the convention, I was using both SRI and QL's lasers to cut parts for my [hockey robot which had its debut that same day]({% link /blog/_posts/2025-07-20-hockey-robot.md %}). But I wanted a mill or router to cut polycarbonate or Delrin, neither of which are safe on the laser.

The present things in front of me, combined with my ideas on pen plotters from 3 years ago, resulted in a realization:

*I could use a pen plotter combined with a handheld jigsaw and a drill to do the same job as a router.*

And the ZenXY was a perfect platform for a large size pen plotter.

## Construction



i wanted something lightweight that could ride on the gantry. servo seemed simple.


## Control

The build guide checks to see if you have a 3D Printer main board laying around, which I didn't at the time. 

So, I already have an Arduino Uno and 2x stepper drivers + 1x servo output: The control board from my drawing arm from 5 years ago! I kept the electronics in a box after disassembling the arm and table, and it was all ready to go. 

I don't have an extra 3d printer main board. that would also be overkill. I have plenty of arduino uno boards though, which would be exactly as much horsepower as i would need.

there are existing servo forks of grbl. list them

I made my own fork.

This involved learning about the pwm registers. this was cool.

it worked pretty well. I will need a second pass on the physical pen holding mechanism

I also was using my own motor driver board. This was kindof annoying. I bought a cnc shield since theyre so cheap

I need a better power solution, and [usb power delivery]() sounds like a good option, so i can run it from the wall with any connector or i can run it off a power bank if necessary.

