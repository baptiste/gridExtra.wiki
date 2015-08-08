-   Arranging multiple plots on a page
    -   Basic strategy
    -   Plot insets
    -   Aligning plot panels
    -   Fix the panel size
    -   Multiple pages?
-   Mixed graphical components
    -   Titles and subtitles
    -   Legends
    -   Tables and other grobs
-   Alternative options
    -   grid viewports and layouts
    -   Other packages/implementations

If you want to arrange multiple plots, you will need to learn a little bit of `grid`, the underlying graphics system used by `ggplot2`.

An individual ggplot object contains multiple pieces -- axes, plot panel(s), titles, legends --, and their layout is defined and enforced via the `gtable` package, itself built around the lower-level `grid` package. The following schematic illustrates the relation between these packages.

![Schematic illustration of the links between packages `ggplot2`, `gtable`, `grid`, and `gridExtra`.](ecosystem.png)

Arranging multiple plots on a page
----------------------------------

To begin, let's create three plots that we can experiment with. When arranging multiple plots on a page, it will usually be easiest to create them, assign them to variables and, ultimately, render them on the graphics device. This strategy also makes it easier to experiment with plot placement independent of content, e.g. using dummy rectangles (`rectGrob()`) in place of the actual plots.

``` r
library(ggplot2)
p1 <- qplot(mpg, wt, data=mtcars, colour=cyl)
p2 <- qplot(mpg, data = mtcars) + ggtitle("title")
p3 <- qplot(mpg, data = mtcars, geom = "dotplot")
p4 <- p1 + facet_wrap(~carb, nrow=1) + theme(legend.position="none") +
  ggtitle("facetted plot")
```

![Basic plots that we want to organise on a page.](arrange-ggplot_files/figure-markdown_github/basic-1.png)

### Basic strategy

The easiest approach to assemble multiple plots on a page is to use the `grid.arrange()` function from the gridExtra package; in fact, we used it in the above illustration. With `grid.arrange()`, one can reproduce the behaviour of the base functions `par(mfrow)`, specifying either the number of rows or columns,

``` r
grid.arrange(p1, p2, nrow=1)
```

![Basic usage of `grid.arrange()`](arrange-ggplot_files/figure-markdown_github/arrange1-1.png)

More complex layouts can be achieved by passing specific dimensions (widths or heights), or even a layout matrix defining the position of each plot in a rectangular grid. For clarity, we'll use a list `gl` of dummy rectangles instead of plots, but the effect is identical.

``` r
grid.arrange(grobs = gl, widths = c(2,1,1),
             layout_matrix = rbind(c(1,2,NA), 
                                   c(3,3,4)))
```

![Illustrating further arguments of `grid.arrange()`, namely `layout_matrix` and relative widths.](arrange-ggplot_files/figure-markdown_github/arrange2-1.png)

Further examples are available in a dedicated `gridExtra` [vignette](https://cran.r-project.org/web/packages/gridExtra/vignettes/arrangeGrob.html).

### Plot insets

A special case of layouts is where one of the plots is to be placed within another, typically as an inset of the plot panel. In this case, `grid.arrange()` cannot help, as it only provides rectangular layouts with non-overlapping cells. Instead, a simple solution is to convert the plot into a *grob*, and place it using `annotation_custom()` within the plot panel.

``` r
g <- ggplotGrob(qplot(1, 1) +
                  theme(plot.background = element_rect(colour = "black")))
qplot(1:10, 1:10) + 
  annotation_custom(grob = g, xmin = 1, xmax = 5, ymin = 5, ymax = 10) +
  annotation_custom(grob = rectGrob(gp=gpar(fill="white")), xmin = 7.5, 
                    xmax = Inf, ymin = -Inf, ymax =5)
```

![Plot inset.](arrange-ggplot_files/figure-markdown_github/inset-1.png)

In the second annotation, we used the convenient shorthand `+/-Inf` to signify the edge of the plot, irrespective of the data range.

An alternative way to place custom annotations within the plots is to use raw grid commands, which we will present at the end of this document. However, note that an advantage of using `annotation_custom` is that the inset plot is embedded in the main plot, therefore the whole layout can be saved with `ggsave()`, which will not be the case for plot modifications at the `grid` level.

### Aligning plot panels

A common request for presenting multiple plots on a single page is to align the plot panels. Often, *facetting* the plot solves this issue, with a flexible syntax, and in the true spirit of the Grammar of Graphics that inspired the ggplot2 design. However, in some situations, the various plot panels cannot easily be combined in a unique plot; for instance when using different geoms, or different colour scales.

`grid.arrange()` makes no attempt at aligning the plot panels; instead, it merely places the objects into a rectangular grid, where they fit each cell according to the varying size of plot elements. The following figure illustrates the typical structure of ggplots.

![Colour-coded structure of examplar ggplot layouts. Note how the panels vary in size from plot to plot, as they accommodate the other graphical components.](arrange-ggplot_files/figure-markdown_github/plotstructure-1.png)

As we can readily appreciate, each plot panel stretches or shrinks according to the other plot elements, e.g. guides, axes, titles, etc. This often results in misaligned plot panels.

In this situation, instead of using `grid.arrange()`, we recommend to switch to the more powerful `gtable` package. In particular, the `rbind()`, `cbind()`, and `join` functions can provide a better alignment. The plots must first be converted to grobs (more specifically, gtables), using the `ggplotGrob()` function. The second step is to `bind` the two gtables, using the sizes from the first object, then assigning them to the maximum. Finally, the resulting object, a gtable, can be displayed using `grid.draw()` (it is no longer a `ggplot`, so `print()` no longer renders it on a device).

``` r
library(gtable)
g2 <- ggplotGrob(p2)
g3 <- ggplotGrob(p3)
g <- rbind(g2, g3, size="first")
g$widths <- unit.pmax(g2$widths, g3$widths)
grid.newpage()
grid.draw(g)
```

![Aligning plot panels. Note that the two y axes have different widths.](arrange-ggplot_files/figure-markdown_github/rbind-1.png)

### Fix the panel size

### Multiple pages?

Mixed graphical components
--------------------------

### Titles and subtitles

### Legends

### Tables and other grobs

Alternative options
-------------------

### grid viewports and layouts

The key concept you'll need to learn about is a viewport: a rectangular subregion of the display. The default viewport takes up the entire plotting region, and by customising the viewport you can arrange a set of plots in just about any way you can imagine.

-   viewports
-   grid.layout
-   frameGrob

Note: incompatible with ggsave

### Other packages/implementations

-   multiplot
-   cowplot
-   layOut or something
