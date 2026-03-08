# Data-Writing-and-Manipulation
# create a sample dataframe
data <- data.frame(
  country = c("Kenya","Tanzania","Uganda"),
  lifeExp = c(66,65,64)
)

# save the data to a CSV file
write.csv(data, "life_expectancy_data.csv", row.names = FALSE)
# create a simple plot
plot(data$lifeExp,
     main="Life Expectancy",
     xlab="Country Index",
     ylab="Years")

# save plot to PNG
png("life_expectancy_plot.png")
plot(data$lifeExp)
dev.off()
write.table(data,
            file="life_expectancy.txt",
            sep="\t",
            row.names=FALSE)
            library(dplyr)

# example dataset
gapminder <- data.frame(
  country = c("Kenya","Kenya","Uganda","Uganda"),
  gapminder %>%
  group_by(country) %>%
  summarise(mean_lifeExp = mean(lifeExp))
  gapminder %>%
  filter(lifeExp > 60)
  gapminder %>%
  mutate(lifeExp_increase = lifeExp - lag(lifeExp))
  gapminder %>%
  group_by(country) %>%
  summarise(
    avg_lifeExp = mean(lifeExp),
    max_lifeExp = max(lifeExp),
    min_lifeExp = min(lifeExp)
  )
  year = c(2000,2005,2000,2005),
  lifeExp = c(60,66,58,64)
)
