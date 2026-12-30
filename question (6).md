# Linux OPPE Question - Question 5

## Problem Statement

Given a CSV of products in a store, find the most expensive and the cheapest product in each category which is currently in stock.

A product is in stock if its `stock` value is greater than `0`.

## Header

The data will not have a header row, but the header of the data is as follows:

```csv
id,product name,category,price,stock
```

## Instructions

- Write your solution in a file named `script.awk`.
- The solution should be an awk script, not a shell script.
- It will be run as follows:

```bash
gawk -f script.awk < q5_input.csv
```

## Sample Input

```csv
1,Classic Kettle,Kitchen,24.99,12
2,Smart Lamp,Home,59.00,0
3,Mini Speaker,Electronics,35.50,7
4,Ultra Blender,Kitchen,89.95,3
5,Eco Bottle,Travel,9.75,0
6,Pro Keyboard,Electronics,120.00,0
7,Compact Charger,Electronics,14.20,25
8,Portable Mouse,Electronics,18.40,9
```

## Sample Output

```text
Category: Kitchen
Most Expensive: Ultra Blender
Cheapest: Classic Kettle

Category: Electronics
Most Expensive: Mini Speaker
Cheapest: Compact Charger
```

## Constraints

- The input CSV will NOT have a header line.
- The output should have the full product name.
- The `price` values are positive numbers with two decimal places and no two products have the same price.
- The `stock` values are whole numbers greater than or equal to `0`.
- Products which are out of stock (`stock` is `0`) must be ignored.
- Categories with no products in stock should be omitted from the output.
- There will be no duplicates in the `id` field.
