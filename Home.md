Here is the code: 

ComparisonH <- read_csv("~/Documents/ComparisonH.csv")
plot(smooth.spline(ComparisonH$Grad, ComparisonH$Money), col = "red", xlab = "Percentage of People with Bachelor Degree or Higher", ylab = "Median Household Income per City", ylim = c(0,210000), main = "Median Household Income vs. Percentage of Higher Education in Ohio Cities")
library(maps)
library(colorspace)
par(mar = c(0,0,0,0))
map(database = "state", regions = "ohio", col = "white", border = "black", fill = TRUE, title(main="Percentage of Bachelor Degree Holders in Central Ohio Cities"))
color=diverge_hcl(length(Cities_in_Franklin$`Degree Rate`))[rank(Cities_in_Franklin$`Degree Rate`)]
symbols(Cities_in_Franklin$Longitude * -1, Cities_in_Franklin$Latitude, circles = rep(1, length(Cities_in_Franklin$Longitude)), add = TRUE, inches=0.05, bg=color)
legend("bottomright", legend = c("0% Earned Degree", "100% Earned Degree"), fill = c("white", "darkblue"))
library(readr)
Cities_in_Franklin <- read_csv("~/Documents/Cities in Franklin.csv")
par(mar = c(0,0,0,0))
map(database = "state", regions = "ohio", col = "white", border = "black", fill = TRUE,  title(main="Median Family Income in Central Ohio Cities"))
color=diverge_hcl(length(Cities_in_Franklin$`Family Income`))[rank(Cities_in_Franklin$`Family Income`)]
symbols(Cities_in_Franklin$Longitude * -1, Cities_in_Franklin$Latitude, circles = rep(1, length(Cities_in_Franklin$Longitude)), add = TRUE, inches=0.05, bg=color)
legend("bottomright", legend = c("$0 Family Income", "$200,000 Family Income"), fill = c("white", "darkblue"))
