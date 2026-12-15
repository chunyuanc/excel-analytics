# tax-inclusive-pricing



## Scenario

A company sells products in Toronto and Calgary. The retail prices for each city must include the applicable sales tax based on the product's base price.



## Sample Data

**Table name:** `taxinclusive`
| Product | Net Price | Toronto Price (including tax) | Calgary Price (including tax) |
|---------|-----------|-------------------------------|-------------------------------|
| 1       | $ 39.00   |                               |                               |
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

```excel
=B10*(1+$A$5)
...
```

```excel
=B10*(1+$B$5)
...
```



## Output

| Product | Net Price | Toronto Price (including tax) | Calgary Price (including tax) |
|---------|-----------|-------------------------------|-------------------------------|
| 1       | $ 39.00   | $ 42.86                       |                               |
| 2       | $ 47.00   | $ 51.65                       |                               |
| 3       | $ 36.00   | $ 39.56                       |                               |
| 4       | $ 29.00   | $ 31.87                       |                               |
| 5       | $ 18.00   | $ 19.78                       |                               |
| 6       | $ 32.00   | $ 35.17                       |                               |



## Source

- [TestDome Excel Online Test - Tax Inclusive](https://www.testdome.com/tests/microsoft-excel-test/132)
