
---

# leibniz_pi.py

A Python program that calculates pi using the Leibniz series.

### How It Works

The series is `pi = 4/1 - 4/3 + 4/5 - 4/7 + 4/9 - ...`. For `i` from 1 to 1999, the denominator `2 * i - 1` gives the odd numbers 1, 3, 5, 7... Odd terms are added and even terms are subtracted. The result is printed with 2 and 10 decimal places and compared with `math.pi`.

### Features

- Leibniz series for pi
- Alternating addition and subtraction
- Formatted output with `%` formatting
- Comparison with `math.pi`

### How to Run

```bash
python leibniz_pi.py
```

### Example

```
The value of p is 3.14
The value of p is 3.1410926536
The real value of pi is 3.1415926536
```

The series converges slowly: after 1999 terms, only 3.141 is correct.
