# Palmer Penguins: Lab04 data dictionary

Course-provided snapshot of the Palmer Penguins observations. Source: Gorman, Williams & Fraser (2014), https://doi.org/10.1371/journal.pone.0090081; curated dataset documentation: https://allisonhorst.github.io/palmerpenguins/ (CC0). This is observed research data, not synthetic data.

Each row describes an individual observed penguin. There is no individual ID column in this snapshot. Identical measurements do not establish duplicate individuals.

| Column | Meaning / values |
|---|---|
| species | Adelie, Chinstrap, Gentoo |
| island | Biscoe, Dream, Torgersen |
| bill_length_mm | Bill length, millimeters |
| bill_depth_mm | Bill depth, millimeters |
| flipper_length_mm | Flipper length, millimeters |
| body_mass_g | Body mass, grams |
| sex | female or male; blank means unavailable |
| year | Observation year: 2007, 2008, or 2009 |

Blank entries mean missing information, not zero. For Lab04, retain raw unchanged and use a separate complete-measurement subset. Do not impute values or remove a row solely because sex is missing. Year is not a body measurement. Findings describe this sample; sample counts do not estimate total island populations.
