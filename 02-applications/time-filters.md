# time-filters



## Scenario

The accounting department needs order records separated into two reporting periods for further analysis.



## Sample Data

**Table name:** `orders`
| Order ID | Date       | State | Total Amount |
|----------|------------|-------|--------------|
| 101      | 6/15/2018  | NY    | $ 1,250.00   |
| 102      | 7/05/2018  | CA    | $ 890.00     |
| 103      | 7/26/2018  | TX    | $ 1,430.00   |
| 104      | 8/31/2018  | NY    | $ 775.00     |
| 105      | 9/07/2018  | CA    | $ 1,620.00   |
| 106      | 10/12/2018 | TX    | $ 985.00     |



## Question

Filter the orders into two worksheets:

- Include all orders from **July 1, 2018** through **August 31, 2018** (inclusive).
- Include all orders **before July 1, 2018** or **after August 31, 2018**.



## Solution

<img width="634" height="255" alt="image" src="https://github.com/user-attachments/assets/3d5e5e8f-8501-45f6-8b5f-6ce1eaf31f81" />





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
