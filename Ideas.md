Brain-storming
--------------


## grobs

- need a linearised (and fully vectorised) version of all low-level grobs, i.e. no gp parameter
inspired by `rect_grob` in gridExtra

- positioning and accessing individual elements in a vectorised grob is difficult: think about an alternative strategy which doesn't require creating multiple individual grobs

## units

Currently units are convenient at high level (many aliases to use), but when it comes to drawing only two types should matter: absolute, vs relative. Maybe those two components could be merged into a complex number, say `s = a + ir`, where `a` is in mm (or inches, whichever makes sense internally), while `r` is a npc.







