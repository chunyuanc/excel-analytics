# tax-inclusive-pricing



## Scenario

A company sells products in Toronto and Calgary. The retail prices for each city must include the applicable sales tax based on the product's base price.



## Sample Data

**Table name:** `taxinclusive`
| Product | Net Price | Toronto Price (including tax) | Calgary Price (including tax) |
|---------|-----------|-------------------------------|-------------------------------|
| 1       | $ 39.00   | *(Formula)*                   | *(Formula)*                   |
| 2       | $ 47.00   |                               |                               |
| 3       | $ 36.00   |                               |                               |
| 4       | $ 29.00   |                               |                               |
| 5       | $ 18.00   |                               |                               |
| 6       | $ 32.00   |                               |                               |

**Table name:** `taxrates`
| City    | Tax Rate |
|---------|----------|
| Toronto | 9.90%    |
| Calgary | 8.95%    |



## Question

Calculate the tax-inclusive retail price for each product in both cities. The formula should reference the tax rate cells.



## Solution

| Product | Net Price | Toronto Price (including tax) | Calgary Price (including tax) |
|---------|-----------|-------------------------------|-------------------------------|
| 1       | $ 39.00   | `=B10*(1+$A$5)`               | `=B10*(1+$B$5)`               |
| 2       | $ 47.00   |                               |                               |
| 3       | $ 36.00   |                               |                               |
| 4       | $ 29.00   |                               |                               |
| 5       | $ 18.00   |                               |                               |
| 6       | $ 32.00   |                               |                               |



## Output

| Product | Net Price | Toronto Price (including tax) | Calgary Price (including tax) |
|---------|-----------|-------------------------------|-------------------------------|
| 1       | $ 39.00   | $ 42.86                       | $ 42.49                       |
| 2       | $ 47.00   | $ 51.65                       | $ 51.21                       |
| 3       | $ 36.00   | $ 39.56                       | $ 39.22                       |
| 4       | $ 29.00   | $ 31.87                       | $ 31.60                       |
| 5       | $ 18.00   | $ 19.78                       | $ 19.61                       |
| 6       | $ 32.00   | $ 35.17                       | $ 34.86                       |



## Source

- [TestDome Excel Online Test - Tax Inclusive](https://www.testdome.com/tests/microsoft-excel-test/132)
