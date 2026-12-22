# Statistics Lab — What I Learned

This README records what I learned from each of the 10 Statistics Lab notebooks, from simulating coin tosses to analysing student grades, classifying SMS messages, and forecasting a time series.

## 1. Coin Toss Simulation and Student Marks

[Open notebook](https://github.com/harshithgowda0365/Statistics-Lab/blob/main/Class%20Programs/1st_class.ipynb)

**What I learned**

- I used NumPy to toss a coin 1,000 times. I counted the heads and divided by 1,000 to find the probability from my simulation. I understood why the answer can change a little each time.
- I also used pandas to store the student marks and find the average. I made bar graphs to compare the marks and to show how many heads and tails I got.

### Graphs

**Student marks**

![Student marks](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-01.webp)

**Coin toss outcome counts**

![Coin toss outcome counts](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-02.webp)

**Repeated coin toss chart**

![Repeated coin toss chart](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-03.webp)

## 2. Discrete Distributions — Binomial, Poisson, and Geometric

[Open notebook](https://github.com/harshithgowda0365/Statistics-Lab/blob/main/Class%20Programs/2nd%20Lab%20Program.ipynb)

**What I learned**

- In the binomial example, I learnt how to find the probability of getting exactly 7 successes in 20 trials. I also used SciPy to find the mean, second moment and skewness.
- For Poisson, I generated samples with different rates and saw how the counts changed. For the geometric distribution, I found the chance of getting the first success on trial 1 and the chance of waiting more than 5 trials.

### Graphs

**Binomial probability mass function**

![Binomial probability mass function](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-04.webp)

**Geometric probability mass function**

![Geometric probability mass function](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-05.webp)

## 3. Continuous Distributions and the Central Limit Theorem

[Open notebook](https://github.com/harshithgowda0365/Statistics-Lab/blob/main/Class%20Programs/3rd_Lab%20Program.ipynb)

**What I learned**

- I learnt that changing the mean moves a normal curve and changing the standard deviation makes it wider or narrower. I checked the 68–95–99.7 rule and used z-scores to find where exam marks stand.
- I used the exponential distribution for a waiting-time example. I checked that the chance of waiting two more units stays the same even if one unit has already passed.
- I took samples of different sizes and plotted their means. As the sample size increased, the graph of the means looked more like a normal curve. I also calculated moments using the original values and their distances from the mean.

### Graphs

**Normal and exponential distributions and central limit theorem simulations**

![Normal and exponential distributions and central limit theorem simulations](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-06.webp)

## 4. Curve Fitting Using Least Squares

[Open notebook](https://github.com/harshithgowda0365/Statistics-Lab/blob/main/Class%20Programs/4th_Lab_Program.ipynb)

**What I learned**

- I learnt how to fit a straight line and quadratic, exponential and power curves to data with some noise. For the exponential and power curves, I used logs to make the fitting easier.
- I plotted the fitted curves with the actual points. I used the difference between actual and predicted values to understand residuals, and I used R² to check how well each curve fitted its own data.

### Graphs

**Least-squares fits for four curve types**

![Least-squares fits for four curve types](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-07.webp)

**Additional figure embedded in the notebook**

![Additional figure embedded in the notebook](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-08.webp)

## 5. Correlation and Regression

[Open notebook](https://github.com/harshithgowda0365/Statistics-Lab/blob/main/Class%20Programs/5th_Lab%20Program.ipynb)

**What I learned**

- I used Pearson correlation to check how study hours and marks are related. I used Spearman correlation to see how closely two judges ranked the same set of items.
- I made two regression lines, one to predict marks from hours and one to predict hours from marks. I used the first line to estimate the marks for 7.5 hours of study and plotted the prediction errors.

### Graphs

**Regression lines, residuals, and Spearman ranks**

![Regression lines, residuals, and Spearman ranks](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-09.webp)

## 6. Sampling Distributions, Confidence Intervals, and Z-Tests

[Open notebook](https://github.com/harshithgowda0365/Statistics-Lab/blob/main/Class%20Programs/6th_Lab_Program.ipynb)

**What I learned**

- I took many samples and compared their means. I saw that the sample means varied less when I increased the sample size, which matched the standard error formula.
- I calculated 90%, 95% and 99% confidence intervals. I saw that the interval got wider when I asked for more confidence.
- I used a z-test for a mean and another z-test for a proportion. In the second example, I checked whether 90 successes out of 200 gave enough evidence of a difference from 40%.

### Graphs

**Sampling distributions, z-test, and standard error**

![Sampling distributions, z-test, and standard error](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-10.webp)

## 7. t-Tests and Chi-Square Tests

[Open notebook](https://github.com/harshithgowda0365/Statistics-Lab/blob/main/Class%20Programs/7th_Lab_Program.ipynb)

**What I learned**

- I learnt when to use the three t-tests. I compared one group with a target score, compared two separate groups, and compared the same people before and after.
- I used a chi-square goodness-of-fit test to check whether the dice counts looked fair. I used a chi-square independence test to check whether two categories were related and Cramér’s V to measure how strong that relation was.

### Graphs

**t distributions, before-and-after measurements, and dice frequencies**

![t distributions, before-and-after measurements, and dice frequencies](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-11.webp)

**Repeated t-test and chi-square figure**

![Repeated t-test and chi-square figure](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-12.webp)

## 8. Student Performance Analysis

[Open notebook](https://github.com/harshithgowda0365/Statistics-Lab/blob/main/Class%20Programs/Analyse_Student_Performance.ipynb)

**What I learned**

- I looked at the students’ maths marks and compared the groups using t-tests. I also compared the first-period marks with the final marks for the same students and checked the overall average against a target of 12.
- I used confidence intervals and Cohen’s d to understand the size of the differences. I used a chi-square test to check whether the mother’s education level was related to passing or failing.
- I checked how study time was related to marks and tried predicting final marks. I first used study time alone and then added details like absences and past failures. I also learnt that the actual marks and predictions must be in the same order when I calculate the error.

### Graphs

**Final grade distribution**

![Final grade distribution](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-13.webp)

**Final grades by gender**

![Final grades by gender](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-14.webp)

**Paired grade differences**

![Paired grade differences](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-15.webp)

**Correlation heatmap**

![Correlation heatmap](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-16.webp)

**Study time and final grade**

![Study time and final grade](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-17.webp)

**Simple linear regression**

![Simple linear regression](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-18.webp)

**Regression diagnostics**

![Regression diagnostics](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-19.webp)

## 9. SMS Spam Detection Using Naive Bayes

[Open notebook](https://github.com/harshithgowda0365/Statistics-Lab/blob/main/Class%20Programs/Spam_Detection_Case_Study.ipynb)

**What I learned**

- I learnt how Bayes’ theorem updates the chance of a message being spam when it contains a word like “free”.
- I converted messages into word counts and used those counts to train a Naive Bayes model. I learnt to build the list of words from the training messages and use the same list for the test messages.
- I used a confusion matrix, precision, recall and F1-score to understand the mistakes. I also changed the cutoff for calling a message spam and saw how it affected missed spam and normal messages wrongly marked as spam. I checked how changing the starting chance of spam affected the model’s result.

### Graphs

**Spam and legitimate message counts**

![Spam and legitimate message counts](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-20.webp)

**Common words by message class**

![Common words by message class](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-21.webp)

**Spam word cloud**

![Spam word cloud](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-22.webp)

**Legitimate message word cloud**

![Legitimate message word cloud](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-23.webp)

**Confusion matrix**

![Confusion matrix](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-24.webp)

**Spam prior and posterior in a worked example**

![Spam prior and posterior in a worked example](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-25.webp)

**Prior sensitivity for a selected message**

![Prior sensitivity for a selected message](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-26.webp)

## 10. Stock Market Returns and Time-Series Forecasting

[Open notebook](https://github.com/harshithgowda0365/Statistics-Lab/blob/main/Class%20Programs/Stock_Market_Analysis.ipynb)

**What I learned**

- I used Infosys closing prices to calculate simple returns and log returns. I plotted the log returns and used tests to check whether they followed a normal distribution.
- I used moving averages to see the trend more clearly and split the series into trend, seasonal and leftover parts. I also checked stationarity before and after taking the difference between consecutive prices.
- I trained on the earlier prices and tested on the later prices to keep the time order. I compared ARIMA with a moving-average baseline and Holt’s method using forecast errors.
- I plotted the next 30 forecast values with a 95% interval. The interval helped me see how uncertain the forecast was.

### Graphs

**Historical closing price**

![Historical closing price](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-27.webp)

**Daily log return distribution**

![Daily log return distribution](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-28.webp)

**Additive decomposition**

![Additive decomposition](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-29.webp)

**Multiplicative decomposition**

![Multiplicative decomposition](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-30.webp)

**Closing prices and moving averages**

![Closing prices and moving averages](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-31.webp)

**ACF and PACF of differenced prices**

![ACF and PACF of differenced prices](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-32.webp)

**ARIMA residuals**

![ARIMA residuals](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-33.webp)

**ARIMA residuals excluding the first observation**

![ARIMA residuals excluding the first observation](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-34.webp)

**Actual prices and ARIMA forecast**

![Actual prices and ARIMA forecast](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-35.webp)

**Forecast comparison**

![Forecast comparison](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-36.webp)

**30-step forecast and 95% interval**

![30-step forecast and 95% interval](https://raw.githubusercontent.com/harshithgowda0365/Statistics-Lab/fd20feb797a567c489a87b076efb1e7f32f47f92/Class%20Programs/graph-37.webp)
