# Statistica-Macroeconomica-Proiect

Macroeconomic statistics analysis for Arges County, comparing 2024 to the base year 2020 across sectors C Manufacturing, F Construction, and G Trade

## Base Data and Price Adjustment

* Employed population in thousand people:
  * C Manufacturing: 72.2 in 2020 and 64.2 in 2024
  * F Construction: 21.5 in 2020 and 21.5 in 2024
  * G Trade: 28.9 in 2020 and 27.8 in 2024
  * Total across the 3 sectors: 122.6 in 2020 and 113.5 in 2024
* Gross investments in tangible assets in million lei:
  * C Manufacturing: 2115 in 2020 and 2445 nominal in 2024
  * F Construction: 383 in 2020 and 458 nominal in 2024
  * G Trade: 367 in 2020 and 845 nominal in 2024
  * Total across the 3 sectors: 2865 in 2020 and 3748 nominal in 2024
* Annual CPI coefficients Dec. over Dec. previous year: 1.08 in 2021, 1.1637 in 2022, 1.0661 in 2023, and 1.0514 in 2024
* Cumulative price index IP = 1.40874, which means a 40.87 percent cumulative price increase

## Values in 2020 Comparable Prices

* C Manufacturing: 1735.5941 million lei in constant 2020 prices, absolute change of minus 379.4059 million lei, real index of 0.820612, real decrease of 17.94 percent
* F Construction: 325.1133 million lei in constant 2020 prices, absolute change of minus 57.8867 million lei, real index of 0.848860, real decrease of 15.11 percent
* G Trade: 599.8270 million lei in constant 2020 prices, absolute change of plus 232.8270 million lei, real index of 1.634406, real increase of 63.44 percent
* Total across the 3 sectors: 2660.5344 million lei in constant 2020 prices, absolute change of minus 204.4656 million lei, real index of 0.928633, real decrease of 7.14 percent

## Excel Formulas Used

* Cumulative price index: `=I27*J27*K27*L27`
* 2024 value in 2020 comparable prices for sector C: `=F37/$J$4`
* Real investment index for sector C: `=(F37/$J$4)/D37`
* Gross investment per employed person in 2020 for sector C: `=D37/D8`
* Real investment per employed person in 2024 for sector C: `=(F37/$J$4)/F8`
* Index of real investment per employed person across total: `=K19/J34`

## Main Takeaways

In Arges County in 2024 compared to 2020, real performance across the three sectors is shaped by 40.87 percent cumulative inflation, a drop of 9.1 thousand employed people or minus 7.42 percent, and a drop of 204.4656 million lei or minus 7.14 percent in real gross investments overall, while Trade grows by 232.8270 million lei or plus 63.44 percent in real terms and strongly lifts investment per worker
