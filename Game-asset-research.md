Wheatley's game assets are probably the best look into how he was intended to be designed, and what he is required to be able to do.

# Expression
Examining Wheatley's scripted motions is done using the Portal 2 Model Viewer, most notably the Sequence tab. This allows us to load any scripted animation sequence and play it, slowing it down, scrubbing to a specific frame, and seeing the subtleties of Wheatley's movement.

After doing this for long enough, a fundamental reality becomes apparent. Wheatley is, essentially, a cartoon character. His design is necessary for his expressiveness, which is arguably the most important part of his design. It must be held in mind that he is really the only on-screen actor for the majority of Portal 2, and so naturally in order to connect with the player he has to be as human as possible, despite being a basketball trashcan thing.

![image](https://github.com/mhitchens/project-wheatley/assets/1898713/22d8f12c-f73b-42b9-8b80-77ab8315a42d)

Take this for example. Wheatley's "face" is mounted to it's base via a Stewart platform, which is pretty cool, except that in order to move this way the pushrods would need to be several times longer than the cylinders, and they would have to travel through his inner case.

**Wheatley's physical design will not be capable of this level of expression as depicted.**

I despise being told something can't be done, but I also respect logic, so logically, either the design must be changed, or the level of expression must be altered. This is helpful since I believe that both are important and one can't just be thrown out to support the other, so in all things, the physical build will find useful compromises that balance both of these things. Also, since part of my plan for this build is to utilize the game's extremely awesome animation sequences, preserving as much of that expressiveness as possible is a key design goal.

# Degrees of freedom
Another thing that becomes alarmingly daunting almost right away is just how many different degrees of freedom Wheatley's components have to move. There is seemingly no unmoving or fixed element to his design around which to base a structure. 
* The eye has pitch and yaw relative to the face
* The face has, essentially, six degrees of freedom relative to the face stage
* The face stage has 360° roll relative to the stage base
* The stage base has 360° pitch relative to the outer shell
* The handles have independent swivel control
* (dies)

Perhaps, in order to manage complexity, it is more useful to identify how his motion is constrained.
* The left and right halves of his outer shell do not move relative to one another, a requirement for his having handles
* I'm sure there must be others

The Model Viewer helps here as well, exposing some useful constraints, particularly, the animation skeleton and the bones that make up that skeleton.

![image](https://github.com/mhitchens/project-wheatley/assets/1898713/0dd1e627-84a1-41c6-9192-ab9d13e4816d)

Here we can see the bone weights for the `sphere_root` bone, the bone around which all other relative skeletal motion is based. This pulls back the curtain a bit on just how flexible this guy is, and what rules govern his animations.

# Scale
While I haven't measured myself, it's been cited in other build videos and documents that Wheatley is roughly 860 mm in diameter in the game files, which is quite large, larger than I would have expected. There's a shot of Wheatley next to a toilet in one scene and he's almost as tall as the tank.

![image](https://github.com/mhitchens/project-wheatley/assets/1898713/4a45ee90-3504-467a-ae63-71fcf8cb3df5)

Now I'll admit, I hadn't ever pictured him this big, which I guess makes sense given the perspective of the player relative to him and the absence of any humanoid characters to compare him to in the game, so it's this image that I *cling to* (YES I KNOW BE QUIET) for justification. Using some guesses with Chell's hands as a reference, Wheatley's size seems to be much tinier than the 860 mm scale.

**Wheatley has no canonical size, and there are many sources to draw on, most of which suggest he's around 330-400 mm.**

We're going to try for 400 mm.
