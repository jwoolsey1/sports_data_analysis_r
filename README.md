# sports_data_analysis_r
sports_data_analysis_r

install.packages("nflfastR")
library(nflfastR)

pbp <- load_pbp(2023)

library(dplyr)
library(ggplot2)

team_stats <- pbp %>%
  filter(!is.na(posteam)) %>%
  group_by(posteam, week) %>%
  summarise(points = sum(epa, na.rm = TRUE))

ggplot(team_stats, aes(x = week, y = points, color = posteam)) +
  geom_line() +
  labs(title = "NFL Team Performance Trends",
       x = "Week",
       y = "Performance Metric (EPA)")
