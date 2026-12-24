---
layout: post
title: Ebro Gamejam - Graveyard Orbit
tags: godot, gamedev, ebro
image:
  path: /blog/img/2026-08-29-graveyard-orbit-game/square.gif
---

{% include mp4_embed.html path="/blog/img/2026-08-29-graveyard-orbit-game/gameplay.mp4" %}

*This is a space-based game I made solo for a month-long gamejam hosted by a Discord server.*

- [Play the game on Itch.io](https://st4rm41d.itch.io/graveyard-orbit)
- [Ebro Game Jam 2026 Homepage](https://itch.io/jam/ebro-game-jam-2026)
- [Ebro Game Jam 2026 Submissions Page](https://itch.io/jam/ebro-game-jam-2026/entries)
- [Source Code on GitHub](https://github.com/starmaid/graveyard-orbit)

## The Jam

Mimi, who is a mod of a friend group discord server, makes a lot of games. E also was the leader of [the last gamejam we did as a server, in 2023]({% link blog/_posts/2023-09-05-gem-game.md %}). Summer was going by, and none of us had gotten very inspired for a new game. Its tough to decide to gamejam, because:

- You have to have some free time (relative to the length of the jam)
- The jam has to be long enough to get what you need done in the free time you have
- The jam has to be short enough to keep you motivated and not just give up
- The theme has to be at least mildly intriguing

If you want to see the full saga of "Picking the theme", [I've quarantined it to a separate post.]({% link blog/_posts/2026-07-14-picking-a-gamejam-theme.md %}). We ended up with "Necromancy and/or Secret Garden".

## The Idea

I was walking into this jam with a previous idea that i made into the [Flashstep demo]({% link blog/_posts/2026-08-03-flashstep-game.md %}). This isn't really a full GAME, its a movement tech. There would be plenty of work to turn a 30-line gdscript file into something balanced that people wanted to play.

Once the theme poll was set in stone, I got to thinking of ideas. I initially wondered if a huge overgrown space station would be a cool setting for the "Secret Garden" theme, but plants and organics are hard to model well and get really high poly counts quickly if you want to be intractable. I wondered if there was something simpler, and I decided to shelve that idea.

I started thinking in the theme of Necromancy instead, and it took me a minute to remember that graveyard orbits are called that, and reviving a satellite could be the angle. There could be some kind of earth-space launches and missions, but again that seemed big to have to model atmospheric effects. I decided to keep it simple and stay in orbit. 

## The Work

I spent the first weekend working on Flashstep, which went public on Aug 3. The goal here was to take a test program and bring it onto Itch.io and discover if there were any hidden gotchas or quirks with web exporting the game. This gave me more confidence in the later stages of the project and enabled me to plan better.

Since I already decided on the movement, I wanted to focus on vibes during the gamejam. I feel like atmosphere and style is very easy to lose sight of when you have a limited time, so I made sure to prioritize some of it first. This resulted in the first demo gif that was specifically for this game on Aug 4.

{% include mp4_embed.html path="/blog/img/2026-08-29-graveyard-orbit-game/demo_1.mp4" %}

This was an interesting demo because I knew I wanted the game to be low-resolution. This was partially due to the vibes, but also a performance choice - I needed it to be playable in browser by the most terrible hardware. This would give me good reach and all members of the ebrosystem could enjoy it.

That first week was spent bringing that grappling system into the game and making it actually pull you towards the target instead of just teleportation. This was definitely a battle between me and the physics engine, but ultimately it behaves better and more logically than Unreal Engine so thats a massive W for godot. By the second weekend, I was also able to add some other movement techs that made it just a bit nicer, like a little kick-off movement when you un-latch from the object.

{% include mp4_embed.html path="/blog/img/2026-08-29-graveyard-orbit-game/demo_2.mp4" %}

That sunday, I also added a particle system for the rope. This was a nice little visual that made it clear you were grappling instead of just being like magically pulled. The rope floats around loosely until you press the button to reel yourself in, where it goes immediately taut. 

{% include mp4_embed.html path="/blog/img/2026-08-29-graveyard-orbit-game/demo_3.mp4" %}

There is a fun little bit of code here to offset and animate the vertices of the ribbon. To get smooth offsets, I actually used a 3D noise sampler and then moved my point in time to get the vectors that would offset the ends of each ribbon segment. Remember, the start and end point have to stay consistent, even if you are moving and the object you are grappled to is moving - so recalculate based on those too.

```
noise_counter += delta
points[0] = in_start
#print(points[0])
for i in range(1, num_points - 1):
  # recalculate in case beginning and end got further from each other
  points[i] = lerp(in_start, in_end, (i / float(num_points)))

  # offset those points randomly
  offsets[i] += Vector3(
      noise_obj.get_noise_3d(offsets[i].x, i, noise_counter), 
      noise_obj.get_noise_3d(offsets[i].y, i, noise_counter), 
      noise_obj.get_noise_3d(offsets[i].z, i, noise_counter)
    ).normalized() * point_move_speed * delta
points[len(points) - 1] = in_end
```

I went back to working on the visuals for the game, and adding the HUD. For the stars, I ended up throwing them through a posterize and actually sampling them once instead of doing it in screen space, which allowed the player to use star tracking for orientation. The earth and moon were also thrown through some posterization and then rasterization so they wouldn't look unreal engine. The HUD itself would involve some UI and some 3D objects for displays. This allowed me to play with some of the more complex parts of Godot's scene composition. 

{% include mp4_embed.html path="/blog/img/2026-08-29-graveyard-orbit-game/stars.mp4" %}

Around this time, two things happened. First, [MagWest](http://www.magwest.org)! An awesome weekend in San Jose playing indie games and listening to video game music, Also great for cosplaying and getting drunk. I didn't get anything done on my game that weekend, so it was a much-needed break.

I also started working on some UI elements, and the highest priority item was the pointer that shows the player their destination location, as a little object in the corner of their HUD. This was where I started creating several scenes in different viewports, and added some complexity to my godot project.

{% include mp4_embed.html path="/blog/img/2026-08-29-graveyard-orbit-game/demo_4.mp4" %}

The next actual game task was to enter blender to model the actual content of the game. I had until now been entirely working on the game on my MS Surface Pro 8 plugged into my desk's docking station, letting my gamer PC just sit idle. After getting back from magwest, I couldn't really bring myself to immediately get working. So I spent a few days after work attempting to shrink the Windows 10 partition on the boot disk and install NixOS. Due to immovable files on Windows this really took a few attempts and like 3 evenings, but eventually we got there. Now that computer is so much more usable, especially for development. 

I then started modeling some objects. I needed both some satellites, which fortunately I already had from the [secret santa gift from december]({% link blog/_posts/2026-01-09-space-probe-lights.md %}) but I also needed random space junk. Probably more junk than satellites. So I just threw some stuff in there.

The most fun think to model was the starting ship, which while just a prop, I think tells some story of the game and emphasizes how the operation is being run. I also got to base it a little bit off the Shuttle-A from the *Orbiter* simulator. Did you know they released a [new 2024 version](https://github.com/orbitersim/orbiter/releases/tag/2024)?

![screenshot of shuttle a from orbiter https://www.orbiterwiki.org/wiki/File:ShuttleA-Orbiter2005P1.jpg](/blog/img/2026-08-29-graveyard-orbit-game/shuttle-a.jpg)

I was able to bring these all into the game and had one more push for the last weekend - level design. I had to take the models I had made and actually make the player try to achieve a goal. This took significantly more brainpower than I was expecting - but I was able to break it down into a few simple ideas.

A critical piece that was missing until this time: I needed it to be impossible to just grapple directly to the destination - there had to be something in the way. I created two limitations: finite length grapple ropes, and radiation zones. The finite length meant that you had to only grapple to nearby objects, obviously. This allowed me to place objects strategically in places that were hard to get to, and the player has to set up their next move. The radiation allowed me to put huge blocks of "don't go here" on the map, which made it more circuitous and non trivial.

For the radiation, I also got the chance to make a fun little animation of the HUD filling with static. This is the initial version.

{% include mp4_embed.html path="/blog/img/2026-08-29-graveyard-orbit-game/demo_5.mp4" %}

Also in that last week I had enough time somewhere to put together a single background song for the game, something that evoked that fear of the unknwon. I just messed around with chords until I found something I liked. This was heavily inspired by the vibes in [Daft Punk's Solar Sailer](https://www.youtube.com/watch?v=f9cKyVJuV2Y) from the TRON Legacy soundtrack. I listened to the chords of that original, and tried to pick out what gave that melancholic vibe. Let me know if you think I captured it.

<iframe width="100%" height="166" scrolling="no" frameborder="no" allow="autoplay; encrypted-media" src="https://w.soundcloud.com/player/?url=https%3A//api.soundcloud.com/tracks/soundcloud%253Atracks%253A2463580146&color=%23ff5500&auto_play=false&hide_related=false&show_comments=true&show_user=true&show_reposts=false&show_teaser=true"></iframe><div style="font-size: 10px; color: #cccccc;line-break: anywhere;word-break: normal;overflow: hidden;white-space: nowrap;text-overflow: ellipsis; font-family: Interstate,Lucida Grande,Lucida Sans Unicode,Lucida Sans,Garuda,Verdana,Tahoma,sans-serif;font-weight: 100;"><a href="https://soundcloud.com/st4rm41d" title="starmaid" target="_blank" style="color: #cccccc; text-decoration: none;">starmaid</a> · <a href="https://soundcloud.com/st4rm41d/graveyard-orbit-soundtrack" title="Graveyard Orbit Soundtrack - Synthdance" target="_blank" style="color: #cccccc; text-decoration: none;">Graveyard Orbit Soundtrack - Synthdance</a></div>

I also had to create some exposition, menus, and the intro somewhere in there. Those were pretty quick to implement so I won't go into detail!

I submitted the game slightly early on August 29. My girlfriend's parents were in town for the weekend, and I left on a work trip [to the mojave desert](https://www.linkedin.com/posts/reliablerobotics_aviationautonomy-flighttesting-mojave-activity-7509284753758568448-XPBH/) on the following Monday, aka the actual due date. No rest for the wicked!

See you next time.