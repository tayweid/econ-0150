# Homework 5.1 | Gradescope

This is an instructor-facing document to make it easy to enter questions into Gradescope. This sheet is the selection form students submit on Gradescope after completing their work in a notebook, taken from the Homework file. 

- Each `## QN` is a parent question. Put its title in the title field and paste its block into the Description box. A parent question can only hold description text; students answer the sub-questions.

- Each `### QN.M` under it is a sub-question. Put its title in the sub-question’s title field and paste its block into the **Problem** box.

- Ignore points. Each sub-question is worth 1 point by default on Gradescope.

Gradescope parses the code directly. Every input field must sit on its own line with no text before or after it, and a question can hold several fields:

- Text is Markdown, and LaTeX goes between `$$`. Images can be inserted with **Insert Image** or as a Markdown link `![alt](url)` to a file on the course site.
- Multiple choice: consecutive `( )` lines become a multiple-choice field, with `(x)` marking the correct answer. A blank line between choices starts a new group.
- Select all: consecutive `[ ]` lines become a select-all field, with `[x]` marking each correct answer. Students must mark every correct answer to get the point.
- Short answer: `[____](answer)` gives a one-line text box, autograded against the answer in parentheses. For numbers, `[____](=2+-0)` accepts any equivalent of 2 and `[____](=2+-0.2)` accepts anything from 1.8 to 2.2. Leave the parentheses empty to grade by hand.
- Free response: `|____|` gives a multi-paragraph text box. Any question with one is graded by hand.
- File uploads: `|files|` lets students upload any file type (a PNG of a figure, a notebook, a PDF). Uploads can be viewed and graded but not annotated.

## Q1: `Revisiting the Recession and Health`

```
Homework is designed to both test your knowledge and challenge you to apply familiar concepts in new applications. Work through the questions in your notebook first, fitting each model, then enter your answers here as selections. You are welcomed and encouraged to work in groups so long as your work is your own.

In Homework 4.1, you estimated a simple relationship between county unemployment and BMI using 2011 BRFSS data, inspired by Zhang, Lamichhane, & Wang (2014):

$$BMI5_i = \beta_0 + \beta_1 \times unemployment\_rate_i + \varepsilon_i$$

Individual characteristics like gender and education may confound this relationship. The Homework 5.1 Notebook loads the same data, which also includes Female, equal to 1 if the respondent is a woman and 0 if the respondent is a man.
```

### Q1.1: `A researcher wants to test whether county unemployment affects BMI, while controlling for gender. Write a regression model to test this question.`

```
(x) $$BMI5_i = \beta_0 + \beta_1 \times unemployment\_rate_i + \beta_2 \times Female_i + \varepsilon_i$$
( ) $$BMI5_i = \beta_0 + \beta_1 \times Female_i + \varepsilon_i$$
( ) $$unemployment\_rate_i = \beta_0 + \beta_1 \times BMI5_i + \beta_2 \times Female_i + \varepsilon_i$$
( ) $$Female_i = \beta_0 + \beta_1 \times unemployment\_rate_i + \beta_2 \times BMI5_i + \varepsilon_i$$
```

### Q1.2: `Start with a simple fixed-effect model, BMI5 ~ Female. Report the estimated coefficients. What does the intercept represent in context? What does the Female coefficient tell us about the gender gap in BMI?`

```
Intercept $$\hat\beta_0$$ (three decimal places)
[____](=27.792+-0.005)

Coefficient on Female $$\hat\beta_1$$ (three decimal places)
[____](=-0.724+-0.005)

(x) The intercept is the average BMI for men, and women's BMI is about 0.72 lower on average
( ) The intercept is the average BMI for women, and men's BMI is about 0.72 lower on average
( ) The intercept is the average BMI for everyone, and women's BMI is about 0.72 lower than that average
( ) The intercept is the average BMI for men, and women's BMI is about 0.72 percent lower on average
```

### Q1.3: `Now fit the model you wrote in part (a). Report the estimated coefficients. Interpret each one in context.`

```
Intercept $$\hat\beta_0$$ (three decimal places)
[____](=27.049+-0.005)

Coefficient on unemployment_rate $$\hat\beta_1$$ (three decimal places)
[____](=0.0932+-0.001)

Coefficient on Female $$\hat\beta_2$$ (three decimal places)
[____](=-0.732+-0.005)

(x) The intercept is the predicted BMI for a man in a county with 0% unemployment. Holding gender constant, a one percentage point higher unemployment rate is associated with a BMI about 0.09 higher. Holding unemployment constant, women's BMI is about 0.73 lower than men's.
( ) The intercept is the average BMI for men. A one percentage point higher unemployment rate is associated with a BMI about 0.09 higher for men only. Women's BMI is about 0.73 lower than men's when unemployment is 0%.
( ) The intercept is the predicted BMI for a woman in a county with 0% unemployment. Holding gender constant, a one percentage point higher unemployment rate is associated with a BMI about 0.09 higher. Holding unemployment constant, men's BMI is about 0.73 lower than women's.
```

### Q1.4: `Compare the coefficient on unemployment_rate in part (c) to the one you estimated in Homework 4.1 (without the gender control). Did it change much? What does this tell you about whether gender is a confounding variable for the unemployment–BMI relationship?`

```
(x) It barely changed (about 0.090 to 0.093), so gender is not an important confounder of this relationship
( ) It fell by about half, so gender explains much of the original relationship
( ) It changed sign, so the original relationship was driven by gender
( ) It barely changed, so gender has no relationship with BMI
```

### Q1.5: `What does this model assume about how unemployment affects BMI for men versus women?`

```
(x) The slope on unemployment is the same for men and women: two parallel lines with different intercepts
( ) The slope on unemployment is different for men and women: two lines with the same intercept
( ) Men and women have the same average BMI at every unemployment rate
( ) Unemployment affects BMI only for the reference group
```

## Q2: `Reading Regression Output`

```
A researcher uses data from n = 150 US counties to study whether hospital admission rates (per 100,000 residents) differ between high-poverty and low-poverty counties, controlling for the share of residents without health insurance. They estimate

$$admission\_rate_i = \beta_0 + \beta_1 \times high\_poverty_i + \beta_2 \times uninsured\_pct_i + \varepsilon_i$$

where high_poverty = 1 if the county poverty rate exceeds 15%, and 0 otherwise. The regression output is in the Homework 5.1 handout and notebook.
```

### Q2.1: `Interpret the intercept (320.50) in context.`

```
(x) The predicted admission rate for a low-poverty county where 0% of residents are uninsured
( ) The predicted admission rate for a high-poverty county where 0% of residents are uninsured
( ) The average admission rate across all 150 counties
( ) The change in the admission rate for a one percentage point higher uninsured share
```

### Q2.2: `Interpret the coefficient on high_poverty (145.30) in context.`

```
(x) High-poverty counties have about 145.30 more admissions per 100,000 residents than low-poverty counties with the same uninsured share, on average
( ) A one percentage point higher poverty rate is associated with about 145.30 more admissions per 100,000 residents, holding the uninsured share constant
( ) High-poverty counties have an admission rate of about 145.30 per 100,000 residents
( ) High-poverty counties have about 145.30 percent more admissions than low-poverty counties
```

### Q2.3: `Interpret the coefficient on uninsured_pct (8.70) in context.`

```
(x) A one percentage point higher uninsured share is associated with about 8.70 more admissions per 100,000 residents on average, holding poverty status constant
( ) Counties with uninsured residents have about 8.70 more admissions per 100,000 residents than counties without
( ) A one percentage point higher uninsured share is associated with about 8.70 more admissions per 100,000 residents in high-poverty counties only
( ) About 8.70% of residents are uninsured in the average county
```

### Q2.4: `What is the predicted admission rate for a high-poverty county where 20% of residents are uninsured?`

```
[____](=639.8+-0.1)
```

### Q2.5: `What is the predicted admission rate for a low-poverty county with the same 20% uninsured rate?`

```
[____](=494.5+-0.1)
```

## Answer check

Verified by running the solutions notebook against `data/BRFSS_cleaned.csv` (229,655 respondents with a BMI; `statsmodels` drops the rest):

- Q1.2: intercept 27.7915, `Female` −0.7238 (standard error 0.025, p prints as 0.000). Average BMI is 27.792 for men and 27.068 for women.
- Q1.3: intercept 27.0495, `unemployment_rate` 0.0932 (standard error 0.006), `Female` −0.7325 (standard error 0.025). All p-values print as 0.000.
- Q1.4: the Homework 4.1 slope is 0.0898. The correlation between `Female` and `unemployment_rate` is 0.02.
- Q2.4: 320.50 + 145.30 + 8.70 × 20 = 639.80. Q2.5: 320.50 + 8.70 × 20 = 494.50.
