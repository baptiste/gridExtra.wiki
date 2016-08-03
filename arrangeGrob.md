-   [Basic usage](#basic-usage)
-   [Title and/or annotations](#title-andor-annotations)
-   [Complex layouts](#complex-layouts)
-   [Nested layouts with `arrangeGrob`](#nested-layouts-with-arrangegrob)
-   [Multiple pages output](#multiple-pages-output)

The `grid` package provides low-level functions to create graphical objects (`grobs`), and position them on a page in specific `viewports`. The `gtable` package introduced a higher-level layout scheme, arguably more amenable to user-level interaction. With the `arrangeGrob/grid.arrange()` pair of functions, `gridExtra` builds upon `gtable` to arrange multiple grobs on a page.

Basic usage
-----------

In this example we mix a few grobs and plots,

``` r
library(gridExtra)
library(grid)
library(ggplot2)
library(lattice)
p <- qplot(1,1)
p2 <- xyplot(1~1)
r <- rectGrob(gp=gpar(fill="grey90"))
t <- textGrob("text")
grid.arrange(t, p, p2, r, ncol=2)
```

![](arrangeGrob_files/figure-markdown_github/basic-1.png)

Title and/or annotations
------------------------

``` r
gs <- lapply(1:9, function(ii) 
  grobTree(rectGrob(gp=gpar(fill=ii, alpha=0.5)), textGrob(ii)))
grid.arrange(grobs=gs, ncol=4, 
               top="top label", bottom="bottom\nlabel", 
               left="left label", right="right label")
grid.rect(gp=gpar(fill=NA))
```

![](arrangeGrob_files/figure-markdown_github/annotations-1.png)

Complex layouts
---------------

We can provide a matrix defining the layout,

``` r
lay <- rbind(c(1,1,1,2,3),
             c(1,1,1,4,5),
             c(6,7,8,9,9))
grid.arrange(grobs = gs, layout_matrix = lay)
```

![](arrangeGrob_files/figure-markdown_github/layout-1.png)

The layout itself may contain holes, but note that for any given grob index the region must be simply connected (no hole),

``` r
hlay <- rbind(c(1,1,NA,2,3),
              c(1,1,NA,4,NA),
              c(NA,7,8,9,NA))
select_grobs <- function(lay) {
  id <- unique(c(t(lay))) 
  id[!is.na(id)]
} 
grid.arrange(grobs=gs[select_grobs(hlay)], layout_matrix=hlay)
```

![](arrangeGrob_files/figure-markdown_github/holes-1.png)

All cells are of equal size by default, but users may pass explicity `widths` and/or `heights` in any valid grid units, or as relative numbers (interpreted as `null`),

``` r
grid.arrange(grobs=gs[1:3], ncol=2, widths = 1:2, 
             heights=unit(c(1,10), c("in", "mm")))
```

![](arrangeGrob_files/figure-markdown_github/sizes-1.png)

Nested layouts with `arrangeGrob`
---------------------------------

The `grid.arrange()` function draws on the device; for more complex layouts, we may want to store the gtable and combine it with other objects, e.g. forming nested layouts. To this end, use `arrangeGrob()`,

``` r
g1 <- arrangeGrob(grobs = gs, layout_matrix = t(lay))
g2 <- arrangeGrob(grobs = gs, layout_matrix = lay)
grid.arrange(g1, g2, ncol=2)
```

![](arrangeGrob_files/figure-markdown_github/grob-1.png)

Multiple pages output
---------------------

Finally, we may want to place grobs on multiple pages; the `marrangeGrob()` function provides a convenient interface for this, also compatible with `ggsave()`.

``` r
set.seed(123)
pl <- lapply(1:11, function(.x) 
             qplot(1:10, rnorm(10), main=paste("plot", .x)))
ml <- marrangeGrob(pl, nrow=2, ncol=2)
## non-interactive use, multipage pdf
## ggsave("multipage.pdf", ml)
## interactive use; calling `dev.new` multiple times
ml
```

![](arrangeGrob_files/figure-markdown_github/marrange-1.png)![](arrangeGrob_files/figure-markdown_github/marrange-2.png)![](arrangeGrob_files/figure-markdown_github/marrange-3.png)
