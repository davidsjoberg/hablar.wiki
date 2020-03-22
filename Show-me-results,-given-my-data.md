![](https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcSyaYrLuMfnSmnOE6QKMjTbxfgZa-S8meir70u4_y-2PvpJkqcQ)

This post describes the need for the function `given` in the `hablar`
package. Its syntax reads like you would say `X given Y`:

    library(dplyr)
    library(hablar)

    x <- c(1, 2, 3)
    y <- c(4, 5, 6)

    x %>% given(y > 4)

    ## [1] 2 3

However, the main reason to use `given` is with its handling of missing
values which in `base` might give you `NA` or even `Inf` or `NaN` when
there are an normal result to be found.

The problems in `base`
----------------------

Often you find yourself in a situation where you want to filter a vector
based upon another vector. In English it could be that you would like to
`take the mean of X given Y`. This is mainly done in `base R` by using
the `[` operator. A simple example:

    x <- c(1, 2, 3)
    y <- c(4, 5, 6)

    mean(x[y > 4])

    ## [1] 2.5

It gets more complicated if any of the vectors contain missing values:

    x <- c(1, 2, 3)
    y <- c(4, NA, 6)

    mean(x[y > 4])

    ## [1] NA

So you need to remove missing values as well:

    mean(x[y > 4 & !is.na(y)])

    ## [1] 3

And if both vectors have missing values the it gets even messier.

    x <- c(NA, 2, 3)
    y <- c(4, NA, 6)

    mean(x[y > 4 & !is.na(y)], na.rm = T)

    ## [1] 3

And in my opinion it starts to produce code that is hard to read and
forces the user to have detailed knowledge about missing values in
multiple columns, a luxury you might not always have time to have. This
is the main reason I wrote `given` and its sibling `given_`

How this is solved with `given` and `given_`
--------------------------------------------

`given` filters a vector based on another logical vector (e.g. `y > 3`).
`given_` does the same but removes missing values from the filtering
vector before filtering. `hablar` have multiple functions with the \*\_
suffix to indicate that it ignores missing values.

    x <- c(1, 2, 3)
    y <- c(4, NA, 6)

    mean(x %>% given_(y > 4))

    ## [1] 3

If both vectors have missing values a user can combine `given_` with
`mean_` from `hablar` that ignores missing values.

    x <- c(1, 2, NA, 4)
    y <- c(4, NA, 6, 7)

    mean_(x %>% given_(y > 4))

    ## [1] 4

The above code is a readable way to get `mean of X given Y > 4` while
ignoring missing values.

Never get `NaN` and `Inf` again!
--------------------------------

When I learnt R i was amazed of some results I was getting, especially
regarding `NaN` and `Inf` when filtering.

### `NaN`

In `base` you sometimes want `X given Y` but no condition fulfill Y.

    x <- c(1, 2, NA)
    y <- c(4, NA, 6)

    mean(x[y > 4], na.rm = T)

    ## [1] NaN

I thought that this was really weird. If there is no non-missing element
given that y should also be above 4, then I would like `NA` to be
returned. In my analysis process I want to numbers or `NA`. With
`given_` this scenario will return `NA`:

    mean(x %>% given_(y > 4))

    ## [1] NA

`Inf`
-----

An almost grotesque result in R is that `min` of zero length vectors
return `Inf`.

    x <- c(1, 2, NA)
    y <- c(4, NA, 6)

    min(x[y > 4], na.rm = T)

    ## [1] Inf

I find this confusing. What I expected is `NA` to indicate that your
data have missing information of this scenario, or just to indicate “I
don’t know”.

Let’s take an example using the `starwars` data set from `dplyr` where
all characters of the series represent a row each.

    starwars %>% 
      group_by(hair_color) %>% 
      summarise(min_female_height = min(height[gender == "female"]))

<table>
<thead>
<tr class="header">
<th style="text-align: left;">hair_color</th>
<th style="text-align: right;">min_female_height</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;">auburn</td>
<td style="text-align: right;">150</td>
</tr>
<tr class="even">
<td style="text-align: left;">auburn, grey</td>
<td style="text-align: right;">Inf</td>
</tr>
<tr class="odd">
<td style="text-align: left;">auburn, white</td>
<td style="text-align: right;">Inf</td>
</tr>
<tr class="even">
<td style="text-align: left;">black</td>
<td style="text-align: right;">163</td>
</tr>
<tr class="odd">
<td style="text-align: left;">blond</td>
<td style="text-align: right;">Inf</td>
</tr>
<tr class="even">
<td style="text-align: left;">blonde</td>
<td style="text-align: right;">168</td>
</tr>
</tbody>
</table>

For each `hair_color` I want to get the minimum height for females.
However, I get the result `Inf` for multiple hair colors. The reason is
that for some groups there are no female character so a zero length
vector is returned to `min` resulting in `Inf`. By switching to `given_`
that returns `NA` if no condition is met then we get the result `NA`
which is more intuitive.

    starwars %>% 
      group_by(hair_color) %>% 
      summarise(min_female_height = min(height %>% 
                                          given_(gender == "female")))

<table>
<thead>
<tr class="header">
<th style="text-align: left;">hair_color</th>
<th style="text-align: right;">min_female_height</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;">auburn</td>
<td style="text-align: right;">150</td>
</tr>
<tr class="even">
<td style="text-align: left;">auburn, grey</td>
<td style="text-align: right;">NA</td>
</tr>
<tr class="odd">
<td style="text-align: left;">auburn, white</td>
<td style="text-align: right;">NA</td>
</tr>
<tr class="even">
<td style="text-align: left;">black</td>
<td style="text-align: right;">163</td>
</tr>
<tr class="odd">
<td style="text-align: left;">blond</td>
<td style="text-align: right;">NA</td>
</tr>
<tr class="even">
<td style="text-align: left;">blonde</td>
<td style="text-align: right;">168</td>
</tr>
</tbody>
</table>

Finish
------

These examples are part of the bigger mission of `hablar` to make R more
intuitive and to give you **Non-Astonishing Results**. For more
information, see [this
post](https://davidsjoberg.github.io/blog/intro-hablar-s/).

------------------------------------------------------------------------
