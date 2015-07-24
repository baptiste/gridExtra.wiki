Welcome to the gridextra wiki!

## Features implemented

[tableGrob](https://github.com/baptiste/gridextra/wiki/tableGrob): display graphical tables with grid graphics

[arrangeGrob](https://github.com/baptiste/gridextra/wiki/arrangeGrob): arrange multiple grid graphics on a page

[ngonGrob](https://github.com/baptiste/gridextra/wiki/ngonGrob): draw regular polygons and ellipses

## Relation to grid, gtable, and ggplot2

Historically, `gridExtra` was based directly on `grid`, but from v>=2.0.0, I decided to switch to `gtable` which offers very convenient and flexible layouts at a higher level. Naturally, `gtable` is itself built on `grid`, so the two remain compatible. Importing `gtable` also let me experiment with improvements for `gtable` functions, without compromising other packages that depend on `gtable`, e.g. `ggplot2`. Since `ggplot2` uses `gtable` for its internal layout, `gridExtra` can help arrange multiple ggplots, like any other grid-based graphics.

## FAQ

1. `print(arrangeGrob(p))` used to plot, now it just prints some information about the gtable. What happened, and what should I do?
`print()` used to draw the results of `arrangeGrob()`, which was a design decision (reluctantly) inherited from lattice and ggplot2. The conventional way of displaying grid-based graphics is `grid.draw()`, and that's what gtable uses. So if you saved a grob `g`, and want to display it, use `grid.draw(g)` (possibly after `grid.newpage()` if you want a blank page below. Incidentally, `ggplot2` recently gained a `grid.draw` method (in the dev version), so this will eventually get a bit more consistent.

BTW, `plot(g)` will produce some output, but meant for debugging only; you really want to use `grid.draw()`.

2. I used `ggsave()` from `ggplot2` to save the grobs returned by `arrangeGrob()`, now it fails. What happened, and what should I do?
The current version of `ggsave()` does some checking that the plot object is of class `ggplot`, which prevents its use for other grobs. `arrangeGrob` used to trick it with a fake "ggplot" class, but it wasn't a good strategy. Instead, I've convinced Hadley to remove the class check in ggsave, which you can get in the dev version of ggplot2.

3. `marrangeGrob` doesn't seem to work with Rstudio.
There was a problem calling `dev.new` with Rstudio's built-in graphics device, [it's now fixed](http://comments.gmane.org/gmane.comp.lang.r.packages.devel/110)