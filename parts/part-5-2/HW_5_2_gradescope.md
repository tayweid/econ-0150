# Homework 5.2 | Gradescope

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

## Q1: `Reading Regression Output with Interactions`

```
Homework is designed to both test your knowledge and challenge you to apply familiar concepts in new applications. Work through the questions in your notebook first, fitting each model, then enter your answers here as selections. You are welcomed and encouraged to work in groups so long as your work is your own.

A researcher studies whether the effect of class size on standardized test scores differs between public and private schools. Using data from n = 300 schools, they estimate

$$score_i = \beta_0 + \beta_1 \times class\_size_i + \beta_2 \times private_i + \beta_3 \times class\_size_i \times private_i + \varepsilon_i$$

where private = 1 for private schools and 0 for public schools. The regression output is in the Homework 5.2 handout and notebook.
```

### Q1.1: `What is the predicted test score for a public school with a class size of 0? What coefficient tells you this?`

```
[____](=88.5+-0.01)

(x) The intercept
( ) The coefficient on class_size
( ) The coefficient on private
( ) The coefficient on class_size:private
```

### Q1.2: `What is the effect of one additional student in class size for a public school? What coefficient tells you this?`

```
[____](=-0.95+-0.001)

(x) The coefficient on class_size
( ) The intercept
( ) The coefficient on private
( ) The coefficient on class_size:private
```

### Q1.3: `What is the effect of one additional student in class size for a private school?`

```
[____](=-0.35+-0.001)
```

### Q1.4: `Interpret the coefficient and p-value on private in context.`

```
(x) At a class size of 0, private schools are predicted to score 5.40 points higher than public schools, but with a p-value of 0.291 this gap is not statistically distinguishable from zero
( ) At every class size, private schools score 5.40 points higher than public schools, and the difference is statistically significant
( ) Private schools score 5.40 points higher for each additional student, but the difference is not statistically significant
( ) There is a 29.1% chance that private schools score higher than public schools
```

### Q1.5: `Interpret the interaction coefficient on class_size:private (0.60) in context. What does it tell us about how class size affects scores differently in public versus private schools?`

```
(x) The class size slope is 0.60 points less negative in private schools (−0.35 instead of −0.95), so larger classes are associated with smaller score losses in private schools
( ) Each additional student raises scores by 0.60 points in private schools
( ) Private schools score 0.60 points higher than public schools at every class size
( ) The class size slope is 0.60 points more negative in private schools, so larger classes hurt private schools more
```

## Q2: `Do Recessions Affect Men and Women Differently? (optional)`

```
This question is optional.

In Homework 5.1, you estimated BMI5 ~ unemployment_rate + Female, which assumes that unemployment affects BMI equally for men and women (parallel lines with the same slope). Let's test whether the effect is different using interaction terms. The Homework 5.2 Notebook loads the same BRFSS data.
```

### Q2.1: `A researcher suspects that the effect of county unemployment on BMI may differ for men and women. Write a regression model that allows the effect of unemployment on BMI to differ by gender. Include both a fixed effect and an interaction term.`

```
(x) $$BMI5_i = \beta_0 + \beta_1 \times unemployment\_rate_i + \beta_2 \times Female_i + \beta_3 \times unemployment\_rate_i \times Female_i + \varepsilon_i$$
( ) $$BMI5_i = \beta_0 + \beta_1 \times unemployment\_rate_i + \beta_2 \times Female_i + \varepsilon_i$$
( ) $$BMI5_i = \beta_0 + \beta_1 \times unemployment\_rate_i + \beta_2 \times unemployment\_rate_i \times Female_i + \varepsilon_i$$
( ) $$BMI5_i = \beta_0 + \beta_1 \times Female_i + \beta_2 \times unemployment\_rate_i \times BMI5_i + \varepsilon_i$$
```

### Q2.2: `Fit an interaction model (without the fixed effect). Report the estimated coefficients. What is the effect of a 1 percentage point increase in county unemployment on BMI for women?`

```
Intercept $$\hat\beta_0$$ (three decimal places)
[____](=26.620+-0.005)

Coefficient on unemployment_rate $$\hat\beta_1$$ (three decimal places)
[____](=0.1366+-0.001)

Coefficient on unemployment_rate:Female $$\hat\beta_2$$ (three decimal places)
[____](=-0.0737+-0.001)

Effect for women (three decimal places)
[____](=0.0629+-0.002)
```

### Q2.3: `Now fit the full model you wrote in part (a). Report all four estimated coefficients. Interpret each one in context.`

```
Intercept $$\hat\beta_0$$ (three decimal places)
[____](=27.837+-0.005)

Coefficient on unemployment_rate $$\hat\beta_1$$ (three decimal places)
[____](=-0.0057+-0.001)

Coefficient on Female $$\hat\beta_2$$ (three decimal places)
[____](=-2.056+-0.005)

Coefficient on unemployment_rate:Female $$\hat\beta_3$$ (three decimal places)
[____](=0.1654+-0.001)

(x) The intercept is the predicted BMI for a man at 0% unemployment, the unemployment coefficient is the slope for men, the Female coefficient is the gap between women and men at 0% unemployment, and the interaction is how much the slope for women differs from the slope for men
( ) The intercept is the predicted BMI for a woman at 0% unemployment, the unemployment coefficient is the slope for women, the Female coefficient is the gap between men and women at 0% unemployment, and the interaction is the slope for men
( ) The intercept is the average BMI, the unemployment coefficient is the slope for everyone, the Female coefficient is the gap between women and men at every unemployment rate, and the interaction is the slope for women
```

### Q2.4: `Based on the full model in (c), calculate the predicted BMI for each of the following.`

```
A male in a county with 5% unemployment
[____](=27.81+-0.02)

A female in the same county
[____](=26.58+-0.02)

A male in a county with 10% unemployment
[____](=27.78+-0.02)

A female in the same county
[____](=27.38+-0.02)
```

### Q2.5: `What does the interaction term tell us about whether the effect of unemployment on BMI differs by gender?`

```
(x) It is positive and statistically significant, so the relationship differs by gender: BMI rises with county unemployment for women but is essentially flat for men
( ) It is not statistically significant, so the parallel lines model from Homework 5.1 is sufficient
( ) It is positive and statistically significant, so BMI rises with county unemployment for men but is essentially flat for women
( ) It shows that women have a higher BMI than men at every unemployment rate
```

## Answer check

Q1 is arithmetic on the table: the private-school slope is −0.95 + 0.60 = −0.35. In the table, `private` has t = 5.40 / 5.100 = 1.059 and p = 0.291 with 296 degrees of freedom.

Q2 verified by running the solutions notebook against `data/BRFSS_cleaned.csv` (229,655 respondents with a BMI):

- Q2.2: intercept 26.6200, `unemployment_rate` 0.1366, `unemployment_rate:Female` −0.0737. The slope for women is 0.1366 − 0.0737 = 0.0629. All p-values print as 0.000.
- Q2.3: intercept 27.8370, `unemployment_rate` −0.0057 (standard error 0.009, p = 0.519), `Female` −2.0556 (standard error 0.095), `unemployment_rate:Female` 0.1654 (standard error 0.011, t = 14.432, p prints as 0.000). The slope for women is 0.1597.
- Q2.4: 27.808, 26.580, 27.780, 27.378. The ±0.02 tolerance accepts answers computed from coefficients rounded to three decimal places.
