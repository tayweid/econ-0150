# Homework 5.3 | Gradescope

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

## Q1: `Adding Numerical Controls to the Recession and Health Model`

```
Homework is designed to both test your knowledge and challenge you to apply familiar concepts in new applications. Work through the questions in your notebook first, fitting each model, then enter your answers here as selections. You are welcomed and encouraged to work in groups so long as your work is your own.

Over the past several assignments, you have progressively built up a model of the relationship between county unemployment and BMI using 2011 BRFSS data: a simple regression in Homework 4.1, a categorical control in Homework 5.1, and interaction effects in Homework 5.2. Zhang et al. (2014) also control for numerical variables like age and income. The Homework 5.3 Notebook loads the same BRFSS data, which also includes AGE (the respondent's age in years), Female (1 if the respondent is a woman), College (1 if the respondent attended college), and Married (1 if the respondent is married).
```

### Q1.1: `A researcher wants to estimate the effect of county unemployment on BMI while controlling for age, gender, college education, and marital status. Write the regression model.`

```
(x) $$BMI5_i = \beta_0 + \beta_1 \times unemployment\_rate_i + \beta_2 \times Female_i + \beta_3 \times AGE_i + \beta_4 \times College_i + \beta_5 \times Married_i + \varepsilon_i$$
( ) $$BMI5_i = \beta_0 + \beta_1 \times unemployment\_rate_i + \varepsilon_i$$
( ) $$unemployment\_rate_i = \beta_0 + \beta_1 \times BMI5_i + \beta_2 \times Female_i + \beta_3 \times AGE_i + \beta_4 \times College_i + \beta_5 \times Married_i + \varepsilon_i$$
( ) $$BMI5_i = \beta_0 + \beta_1 \times unemployment\_rate_i \times Female_i \times AGE_i \times College_i \times Married_i + \varepsilon_i$$
```

### Q1.2: `Fit a multiple regression with both unemployment and age. Report the estimated coefficients. Interpret each one using "holding constant" language. How does the coefficient on unemployment_rate compare to your simple regression from Homework 4.1?`

```
Intercept $$\hat\beta_0$$ (three decimal places)
[____](=26.538+-0.005)

Coefficient on unemployment_rate $$\hat\beta_1$$ (three decimal places)
[____](=0.0897+-0.001)

Coefficient on AGE $$\hat\beta_2$$ (three decimal places)
[____](=0.0020+-0.001)

(x) Holding age constant, a one percentage point higher unemployment rate is associated with a BMI about 0.09 higher; holding unemployment constant, one more year of age is associated with a BMI about 0.002 higher. The unemployment coefficient is essentially the same as in Homework 4.1.
( ) Holding age constant, a one percentage point higher unemployment rate is associated with a BMI about 0.09 higher; holding unemployment constant, one more year of age is associated with a BMI about 0.002 higher. The unemployment coefficient is about half what it was in Homework 4.1.
( ) A one percentage point higher unemployment rate is associated with a BMI about 0.09 higher only for respondents of age 0; one more year of age is associated with a BMI about 0.002 higher only in counties with 0% unemployment. The unemployment coefficient is essentially the same as in Homework 4.1.
```

### Q1.3: `Now fit the full model you wrote in part (a). Report the estimated coefficients. How does the coefficient on unemployment_rate compare to the simple model from Homework 4.1? Has the sign, magnitude, or significance changed?`

```
Coefficient on unemployment_rate $$\hat\beta_1$$ (three decimal places)
[____](=0.0812+-0.001)

Coefficient on Female $$\hat\beta_2$$ (three decimal places)
[____](=-0.756+-0.005)

Coefficient on AGE $$\hat\beta_3$$ (three decimal places)
[____](=0.0012+-0.001)

Coefficient on College $$\hat\beta_4$$ (three decimal places)
[____](=-0.992+-0.005)

Coefficient on Married $$\hat\beta_5$$ (three decimal places)
[____](=-0.085+-0.005)

(x) Still positive and statistically significant, and slightly smaller (about 0.081 compared with 0.090)
( ) Still positive, but no longer statistically significant
( ) Now negative and statistically significant
( ) Still positive and statistically significant, and about twice as large
```

## Q2: `Reading Regression Output with Multiple Controls`

```
A labor economist studies the determinants of hourly wages using a sample of n = 500 full-time workers. They estimate

$$wage_i = \beta_0 + \beta_1 \times experience_i + \beta_2 \times education_i + \beta_3 \times urban_i + \varepsilon_i$$

where experience is years of work experience, education is years of schooling, and urban = 1 if the worker lives in an urban area. The regression output is in the Homework 5.3 handout and notebook.
```

### Q2.1: `Interpret the coefficient on experience (0.45) in context. What does "holding constant" mean here?`

```
(x) Comparing workers with the same education and the same urban status, one more year of experience is associated with an hourly wage about $0.45 higher on average
( ) One more year of experience is associated with an hourly wage about $0.45 higher, but only for workers with zero years of education living in rural areas
( ) One more year of experience raises a worker's hourly wage by 0.45 percent, as long as their education does not change afterward
( ) Workers with experience earn about $0.45 more per hour than workers without experience
```

### Q2.2: `Interpret the coefficient on education (1.85) in context.`

```
(x) Holding experience and urban status constant, one more year of schooling is associated with an hourly wage about $1.85 higher on average
( ) Workers with a college education earn about $1.85 more per hour than workers without one
( ) Holding experience and urban status constant, one more year of schooling is associated with an hourly wage about 1.85 percent higher
( ) The average worker has 1.85 more years of schooling than experience
```

### Q2.3: `Interpret the coefficient on urban (2.90) in context. How is the interpretation of a binary control variable different from a numerical one?`

```
(x) Holding experience and education constant, urban workers earn about $2.90 more per hour than rural workers on average. A binary coefficient is a difference between two groups, not a change per one-unit increase.
( ) Holding experience and education constant, each additional year lived in an urban area is associated with an hourly wage about $2.90 higher. A binary coefficient is read the same way as a numerical one.
( ) Urban workers earn about $2.90 per hour on average. A binary coefficient is the average for the group coded 1.
( ) Holding experience and education constant, rural workers earn about $2.90 more per hour than urban workers on average. A binary coefficient is a difference between two groups, not a change per one-unit increase.
```

### Q2.4: `What is the predicted hourly wage for a worker with 10 years of experience, 16 years of education, living in an urban area?`

```
[____](=40.2+-0.01)
```

### Q2.5: `What is the predicted hourly wage for a worker with the same experience and education, but living in a rural area?`

```
[____](=37.3+-0.01)
```

## Answer check

Verified by running the solutions notebook against `data/BRFSS_cleaned.csv`:

- Q1.2 (229,528 respondents with a BMI and an age): intercept 26.5375, `unemployment_rate` 0.0897 (standard error 0.006, p prints as 0.000), `AGE` 0.0020 (standard error 0.001, p = 0.003). The Homework 4.1 slope is 0.0898.
- Q1.3 (229,525 respondents): intercept 27.8026, `unemployment_rate` 0.0812 (standard error 0.006, t = 14.416, p prints as 0.000), `Female` −0.7559, `AGE` 0.0012 (p = 0.088), `College` −0.9922, `Married` −0.0854 (p = 0.001). Adding `College` alone to the simple model moves the unemployment slope to 0.0795; the other controls move it very little.
- Q2.4: 3.20 + 0.45 × 10 + 1.85 × 16 + 2.90 = 40.20. Q2.5: 3.20 + 4.50 + 29.60 = 37.30.
