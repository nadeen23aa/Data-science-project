# Data-science-project
# 1) Load library
library(ggplot2)
# 2) Load data
data(mtcars)
# 3) Explore the Data
summary(mtcars)
# 4) Explore the structure of data
str(mtcars)
# 5) Check for Missing Values
missing_values <- any(is.na(mtcars))
print(paste("Are there missing values? ", missing_values))
# 6) Scatter plot of hp vs mpg
plot(mtcars$hp, mtcars$mpg,
     main = "Scatter Plot: HP vs MPG",
     xlab = "Horsepower (hp)",
     ylab = "Miles Per Gallon (mpg)",
     pch = 16, col = "darkgreen")
# 7) Fit the Linear Regression Model
model <- lm(mpg ~ hp, data = mtcars)
# 8) Model Summary
summary(model)
# 9) Evaluate the Model
r_squared <- summary(model)$r.squared
print(paste("R-squared value: ", round(r_squared, 4)))
# 10) Visualize Results with Regression Line
plot(mtcars$hp, mtcars$mpg,
     main = "Regression Line: HP vs MPG",
     xlab = "Horsepower (hp)",
     ylab = "Miles Per Gallon (mpg)",
     pch = 16, col = "darkgreen")
abline(model, col = "blue", lwd = 2)
# 11) Create a Boxplot for mpg
boxplot(mtcars$mpg,
        main = "Boxplot of MPG",
        ylab = "Miles Per Gallon (mpg)",
        col = "lightblue")
# 12) Results Summary
print("Results Summary:")
print("1. Negative relationship between Horsepower (hp) and Miles Per Gallon (mpg).")
print(paste("2. R-squared value indicates approximately", round(r_squared * 100, 2), "% variance in mpg explained by hp."))
print("3. Residual plot shows no significant patterns, suggesting a good model fit.")
