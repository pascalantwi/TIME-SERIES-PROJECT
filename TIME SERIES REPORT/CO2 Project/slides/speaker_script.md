# Speaker script (simple English): Modeling and Forecasting Monthly Atmospheric CO2 at Mauna Loa

Pascal Antwi, STA6938 Time Series. About 15 minutes; timing cues in brackets.

## Slide 1: Title

[0:00 -- 0:20] Good morning. My name is Pascal Antwi. My project is about carbon dioxide, CO2, in the air. I use monthly data from Mauna Loa in Hawaii, from 1958 to 2026. I will build a model for the data and use it to forecast CO2 up to 2030.

## Slide 2: Roadmap

[0:20 - 0:50] Here is the plan for my talk. First, why this topic matters and what the data look like. Then I check the trend and the seasonal pattern. Next I choose a model, test it, and check that it fits well. Finally, I show the forecasts. I want to answer three questions: How fast is CO2 going up? Is it going up faster over time? And how high will it be by 2030?

## Slide 3: Background and motivation

[0:50 - 2:00] Why study CO2? CO2 is the main gas that is warming our planet. Climate targets depend on how fast CO2 goes up, and on when it passes important levels, like 440 parts per million. So good forecasts of CO2 are useful for science and for policy. This data set is also very good for time series work. It has a clear trend, a clear yearly pattern, and each month is linked to the months before it. We already know that CO2 is going up. What we need to know is how fast, whether it is speeding up, and what levels to expect, with a clear measure of uncertainty. My four goals on the right come from these questions.

## Slide 4: The data: Mauna Loa monthly CO2

[2:00 - 2:40] The data come from NOAA, the United States agency that measures CO2 at Mauna Loa. Anyone can download the data online. There are 822 months, from March 1958 to August 2026, and no months are missing. In that time, CO2 went up from about 316 to about 428 parts per million. That is an increase of 112, or 35 percent.

## Slide 5: Step 1: the time plot

[2:40 - 3:20] The first step is always to plot the data. This plot shows two things very clearly. First, CO2 goes up all the time; this is the trend. Second, there is a pattern that repeats every 12 months; this is the seasonal pattern. Because the average level keeps changing over time, the series is not stationary. So I need to remove the trend and the seasonal pattern before I can fit a model.

## Slide 6: Decomposition: trend plus a stable seasonal cycle

[3:20 - 4:15] Here I split the series into three parts: the trend, the seasonal pattern, and what is left over. The trend explains about 97 percent of all the variation. Every year, CO2 is highest in May and lowest in October. This is because plants in the northern half of the world take in CO2 when they grow in summer. The yearly up-and-down is about 6 parts per million, and it stays almost the same size over the years, even though the level went up a lot. So I do not need a log transformation. A simple additive model is fine.

## Slide 7: The growth rate is accelerating

[4:15 - 5:00] This plot shows how much CO2 goes up in one year. In the 1960s it went up by less than 1 part per million each year. Now it goes up by about 2.5 each year. So the yearly increase has tripled. CO2 is not only going up; it is going up faster and faster. The biggest jumps were in 2016 and 2024. Both were El Nino years, when the weather pattern adds extra CO2 to the air.

## Slide 8: Achieving stationarity

[5:00 - 6:00] Now I check stationarity with the ACF plots. The ACF shows how strongly each month is linked to earlier months. The blue band is the 95 percent confidence band; bars outside it are significant. For the raw data, the bars stay very high and go down very slowly. That means the data are not stationary. After taking the difference from one month to the next, the bars at 12, 24 and 36 months are still high. So I also take the difference from one year to the next. The ADF test agrees: before differencing, the data are not stationary; after both differences, they are. I call this new series W.

## Slide 9: Estimation versus differencing

[6:00 - 6:45] I also tried another way to remove the trend: a regression on time and on the months. It looks very good at first, with an R-squared of 0.9994. But the errors are not random. They are strongly linked from month to month. The Durbin-Watson value is 0.17, but it should be close to 2. Even when I modeled the errors, the problem stayed. So the regression approach is not good enough, and differencing is the better choice.

## Slide 10: Identification from the ACF and PACF of W_t

[6:45 - 7:45] This slide shows how I chose the model. First, the Ljung-Box test says W is not just random noise, so it needs a model. Then I look at the shape of the two plots. The ACF has two big bars, at lag 1 and at lag 12, and then the bars drop to almost zero. We say the ACF cuts off. The PACF goes down slowly, both at the first few lags and at lags 12, 24 and 36. We say the PACF tails off. When the ACF cuts off and the PACF tails off, it points to a moving-average model. The blue band helps me see which bars are clearly significant. Two small bars at lags 14 and 23 just touch the band, but this can happen by chance, so I do not use them. This gives the seasonal ARIMA model in the box.

## Slide 11: Model selection: AIC and SBC

[7:45 - 8:30] To check my choice, I compared nine models. I used SBC to compare them; a lower SBC means a better balance between fit and simplicity. My model, with only two parameters, has the lowest SBC. One bigger model has a slightly lower AIC, but SBC prefers simple models when we have a lot of data. The models with AR terms, or with a seasonal AR term, fit worse. So the simple model wins.

## Slide 12: Four model families compared

[8:30 - 9:30] I also compared four types of model: ARMA, ARIMA, regression with ARMA errors, and seasonal ARIMA. For each type I picked the best version. Only the seasonal ARIMA leaves errors that look like random noise. The other three still leave a pattern at lag 12, which means they miss the yearly pattern. So the seasonal ARIMA is the right type of model for this data, and it needs only two parameters.

## Slide 13: Estimates, hypothesis tests and confidence intervals

[9:30 - 10:30] These are the estimated parameters. The first one, theta, is 0.389. The seasonal one, capital theta, is 0.870. Both are highly significant: their p-values are less than 0.001, and their 95 percent confidence intervals do not include zero. A second method, least squares, gives almost the same numbers, so the results are stable. The model is also invertible, which means it can be used for forecasting. In simple words: about 39 percent of a surprise in one month is undone the next month, and the yearly pattern is very stable from year to year.

## Slide 14: Model adequacy: residual diagnostics

[10:30 - 11:20] Next I check if the model fits well, by looking at the errors. The errors pass the Ljung-Box test at lags 6, 12, 18 and 24, so they look like random noise. Their spread stays the same over time. In the ACF of the errors, only one small bar, at lag 3, goes just outside the band, and that can happen by chance. The errors are close to normal, but not perfect. This is because of five unusual months, such as April 2016, during a strong El Nino.

## Slide 15: Remedial measures

[11:20 - 12:10] I tried two fixes. First, I added an AR term to remove the small bar at lag 3. The new term was significant, but the bigger model forecast worse on new data, so I kept the simple model. Second, I removed the five unusual months and fitted the model again. The results almost did not change, and the errors then passed the normality tests. So my conclusions are reliable.

## Slide 16: Forecast evaluation

[12:10 - 13:00] How good is the model at forecasting? I tested it many times on data it had not seen. Every year from 2000 to 2022, I fitted the model and forecast the next 12 months. That gives 276 forecasts. The average error was only about 0.55 parts per million. And 96 percent of the real values fell inside the 95 percent forecast intervals, which is very close to what we expect. It was the best of the four model types, and as good as Holt-Winters smoothing.

## Slide 17: Forecasts to 2030

[13:00 - 13:50] Finally, here is the forecast to 2030. The model says CO2 will pass 440 parts per million for the first time in April 2030. The 95 percent forecast interval is from about 438 to 444. CO2 keeps going up by about 2.4 parts per million every year. The shaded band gets wider over time, because the further ahead we forecast, the less certain we are.

## Slide 18: Conclusions

[13:50 - 14:50] To finish, here are my main points. One: CO2 has a strong trend and a yearly pattern, so I needed two differences to make it stationary. Two: the best model is the seasonal ARIMA with two moving-average terms; both terms are significant and the errors look like random noise. Three: this model forecast better than the other model types. Four: CO2 is going up faster and faster, now about 2.4 parts per million a year, and it will pass 440 in April 2030. One limit is that the model only uses past CO2, so it cannot predict El Nino jumps. Adding climate or emissions data would be a good next step.

## Slide 19: Thank you

[14:50 - 15:00] Thank you for listening. I am happy to answer your questions.

## Backup: residual ACF of the four model families

Backup, only if asked why the other models were rejected: this shows the errors of the best model of each type. Only the seasonal ARIMA, panel d, has no big bars at lags 12, 24 and 36.

## Backup: 36-month hold-out forecasts

Backup, only if asked about recent forecasts: these forecasts were made in August 2023 for the next three years. All the models were too low in 2024, because of the strong El Nino, which no model based only on past CO2 can predict.

## Backup: Ljung-Box $p$-values by lag

Backup, only if asked about the Ljung-Box test: these are the test p-values for lags up to 36. For my final model they stay above 0.05 from lag 6 onwards, so the errors look like random noise.
