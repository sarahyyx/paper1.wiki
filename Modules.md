[Home](./)
<hr>

The different modules present within this repo is shown here. 
For a more involved description of the modules, Please refer 
to the associated API for each module.

# `table1`

#### Specs:

| Type | Information                                                            |
|------|------------------------------------------------------------------------|
| Path | [`modules/table1.py`](../blob/master/src/modules/table1/table1.py) |
| API  | [link](https://sarahyyx.github.io/paper1/modules.table1.html)                  |

#### Description 

This module will generate two tables in the database that contains sample population needed for Table 1
as well as the mental disorder diagnoses for each user in the sample population:
 - sarah.test2
 - sarah.test3


# `fig1`

#### Specs:

| Type | Information                                                            |
|------|------------------------------------------------------------------------|
| Path | [`modules/fig1.py`](../blob/master/src/modules/fig1/fig1.py) |
| API  | [link](https://sarahyyx.github.io/paper1/modules.fig1.html)                  |

#### Description 

This module uses the sample population from the table1 module to generate the percentage of each race that is diagnosed with a certain mental health diagnosis. This percentage is represented as a bar chart, Figure 1. 

# `table2`

#### Specs:

| Type | Information                                                            |
|------|------------------------------------------------------------------------|
| Path | [`modules/table2.py`](../blob/master/src/modules/table2/table2.py) |
| API  | [link](https://sarahyyx.github.io/paper1/modules.table2.html)                  |

#### Description 

This module extracts the users diagnosed with SUD from the sample population, categorises them into various substance categories, then generates the prevalence (in %) of each substance category in Table 2. A new table sarah.test4 is also created that provides this information.

# `table3`

#### Specs:

| Type | Information                                                            |
|------|------------------------------------------------------------------------|
| Path | [`modules/table3.py`](../blob/master/src/modules/table3/table3.py) |
| API  | [link](https://sarahyyx.github.io/paper1/modules.table3.html)                  |

#### Description 

This module performs a logistic regression of substance use disorder (SUD) diagnoses among people aged 12 years or older, and generates the odds ratios and 95% confidence interval for the variables.

# `table4`

#### Specs:

| Type | Information                                                            |
|------|------------------------------------------------------------------------|
| Path | [`modules/table4.py`](../blob/master/src/modules/table4/table4.py) |
| API  | [link](https://sarahyyx.github.io/paper1/modules.table4.html)                  |

#### Description 

This module performs a logistic regression of having a comorbid substance use disorder (SUD) diagnoses among people aged 12 years or older, and generates the odds ratios and 95% confidence interval for other diagnoses.

