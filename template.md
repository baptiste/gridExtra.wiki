-   [The problem](#the-problem)
-   [A proposed solution: templates](#a-proposed-solution-templates)
    -   [Framing](#framing)
    -   [Exporting a template](#exporting-a-template)

The problem
-----------

Aligning plots is not always a nightmare, mostly because we do it on a daily basis.

You first export your graphics. Hmmm, the layout ain't quite right. Back to tweaking the code.

A proposed solution: templates
------------------------------

Think of any plot is a 3x3 gtable, the core of which consists of plot panel(s). We can colour-code those areas, export the abstract layout, manipulate its dimensions, and use it as a template to size and position the actual plot objects.

### Framing

Consider two representative plots,

``` r
library(ggplot2)
library(gridExtra)
library(grid)

p1 <- ggplot(mtcars, aes(mpg, wt, colour = factor(cyl))) +
  geom_point() 

p2 <- ggplot(mtcars, aes(mpg, wt, colour = factor(cyl))) +
  geom_point() + facet_wrap( ~ cyl, ncol=2, scales = "free") +
  guides(colour="none") +
  theme()

grid.arrange(p1, p2, nrow=1)
```

![](template_files/figure-markdown_github/plots-1.png)

The `gtable_frame` function wraps the gtable into a `3x3` gtable, with the central cell embedding the plot panel(s). The resulting gtables are easily aligned (because they have a consistent number of cells, as opposed to arbitrary gtables representing straight ggplots).

``` r
library(egg)
g1 <- ggplotGrob(p1); g2 <- ggplotGrob(p2)
fg1 <- gtable_frame(g1, debug=TRUE); fg2 <- gtable_frame(g2, debug=TRUE)
grid.newpage()
fg12 <- cbind(fg1, fg2)
grid.draw(fg12)
```

![](template_files/figure-markdown_github/frame-1.png)

### Exporting a template

For the purpose of aligning plot elements, we don't need to deal with the actual plots, the `3x3` rectangular strucure is enough. We can thus remove the messy details and only have rectangular grobs.

``` r
gtable_abstract <- function(g){
  rm <- grepl("debug", g$layout$name, fixed = TRUE)
  g$layout <- g$layout[!rm, ,drop = FALSE]
  g$grobs <- NULL
  nc <- ncol(g); nr <- nrow(g)
  tl <- data.frame(expand.grid(t=seq_len(nr), l=seq_len(nc)))
  tl$name <- ifelse(g$layout[g$layout$t==tl$t & g$layout$l==tl$l, "name"] == "panel", 
                    "panel", "border")
  tl$grob <- ifelse(tl$name == "panel", 
                    list(rectGrob(gp=gpar(fill="grey92", lwd=0.2, col="black"))),
                    list(rectGrob(gp=gpar(fill="grey98", lwd=0.1, col="grey50"))) )
  g <- gtable::gtable_add_grob(g, tl$grob, t=tl$t, l=tl$l, name="tpl")
  g$layout$clip <- FALSE
  g
}
grid.draw(gtable_abstract(fg12))
```

![](template_files/figure-markdown_github/abstract-1.png)

We can now write this template into a file.

``` r
library(gridSVG)
```

    ## 
    ## Attaching package: 'gridSVG'

    ## The following object is masked from 'package:grDevices':
    ## 
    ##     dev.off

``` r
grid.draw(gtable_abstract(fg12))
grid.export("test.svg")
```

![](template_files/figure-markdown_github/svgexport-1.png)![](template_files/figure-markdown_github/svgexport-2.png)![](template_files/figure-markdown_github/svgexport-3.png)
