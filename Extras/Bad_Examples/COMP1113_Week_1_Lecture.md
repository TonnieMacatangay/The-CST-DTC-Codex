---
tags:
  - BCIT
  - CST
  - COMP1113
Date Created: 2026-09-16 15:27
---
# Introduction

## Marks Breakdown
Quizzes - 30% (done during Labs)
Assignments - 10%
Midterm Exam - 20%
Final Exam - 30%

# Positional Number Systems (PNS)
- Numbers are made of digits
- Digits are individual symbols used to construct a number within a PNS. The population of digits within a PNS depends on the base/radix value (`b`) of the PNS.
$$
b \gt 1
$$
Note, `b` must be greater than one. `b` also determines the number of digits available.
E.g., 
- if `b = 10` (decimal), we'll have:
`0, 1, 2, 3, 4, 5, 6, 7, 8, 9`

- if `b = 5` (quintery), we'll have:
`0, 1, 2, 3, 4`

- if `b = 12` (duodecimal), we'll have:
`0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A, B`

The significance of each digit within a number is determined by its position within the number. 
If we are in base `b`, where `b` is some whole number larger than 1, then there are `b`-many digits in this number system. They are:
`0, 1, 2, ..., b-1`

# Converting from any Base to Decimal
If we look at the number,
$$
(wx.yz)_b
$$
where `w`, `x`, `y`, `z`, are base `b` digits from above,
`w` is the `Most Significant Digit` (MSD), 
`z` is the `Least Significant Digit` (LSD), and
`.` in the middle is called the `Radix Point`.
then
$$
(wx.yz)_b = w*b^1 + x*b^0 + y*b^{-1} + z*b^{-2}
$$
> [!NOTE] NOTE
> FOLLOW THIS FORMULA WHEN CONVERTING ANY NUMBER FROM A DIFFERENT BASE, INTO DECIMAL

---
Example:
If `b = 4`, then there are 4 digits: `0, 1, 2, 3`. 
Given the number, 123.2<sub>4</sub>, convert this to decimal:
First, separate out each digit to match the formula above
$$
123.2_4 = 1*4^2\:+\:2*4^1\:+\:3*4^0\:+\:2*4^{-1}
$$
Then, simply solve the equation
$$
123.2_4 = 16\:+\:8\:+\:3\:+\:{\frac 2 4}
$$
$$
123.2_4 = 27.5_{10}
$$
Therefore, the number expressed as 123.2<sub>4</sub> in base 4 number system is equivalent to the number 27.5<sub>10</sub> in decimal system.

## Number Systems
- Decimal Number System (Base 10)
Digits in base 10: `0, 1, 2, 3, 4, 5, 6, 7, 8, 9`
$$
123.456_{10} = 1*10^{2}\:+\:2*10^{1}\:+\:3*10^{0}\:+\:4*10^{-1}\:+\:5*10^{-2}\:+\:6*10^{-3}
$$

- Binary Number System (Base 2)
Digits in Base 2 (also called `bits`): `0, 1`
$$
1011.1_2 = 1*2^{3}\:+\:0*2^{2}\:+\:1*2^{1}\:+\:1*2^{0}\:+\:1*2^{-1}
$$
$$
= 11.5_{10}
$$
- Octal Number System (Base 8)
Digits in Base 8: `0, 1, 2, 3, 4, 5, 6, 7`
$$
2301.12_8 = 2*8^{3}\:+\:3*8^{2}\:+\:0*8^{1}\:+\:1*8^{0}\:+\:1*8^{-1}\:+\:2*8^{-2}
$$
$$
= 1217.15265_{10}
$$

- Hexadecimal Number System (Base 16)
Digits in Base 10: `0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15`
Digits in Base 16: `0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A, B, C, D, E, F`
$$
C15F_{16} = C*16^{3}\:+\:1*16^{2}\:+\:5*16^{1}\:+\:F*16^{0}
$$

Then, you can convert any letters (Hexadecimal Digits) into numbers (Decimal Digits)
$$
C15F_{16} = (12)*16^{3}\:+\:1*16^{2}\:+\:5*16^{1}\:+\:(15)*16^{0}
$$
$$
= 49,503_{10}
$$
---
## Practice - Convert to Decimal
- 101.1<sub>2</sub>
$$
101.1_2 = 1*2^{2}\:+\:0*2^{1}\:+\:1*2^{0}\:+\:1*2^{-1} = 5.5_{10}
$$
- 101.1<sub>16</sub>
$$
101.1_{16} = 1*16^{2}\:+\:0*16^{1}\:+\:1*16^{0}\:+\:1*16^{-1} = 257.0625_{10}
$$
- FAE<sub>16</sub>
$$
FAE_{16} = 15*16^{2}\:+\:10*16^{1}\:+\:14*16^{0} = 4014_{10}
$$
- ABC3<sub>16</sub>
$$
ABC3_{16} = 10*16^{3}\:+\:11*16^{2}\:+\:12*16^{1}\:+\:3*16^{0} = 43,971_{10}
$$
- 702.2<sub>8</sub>
$$
702.2_{8} = 7*8^{2}\:+\:0*8^{1}\:+\:2*8^{0}\:+\:2*8^{-1} = 450.25_{10}
$$
- 24<sub>5</sub>
$$
24_{5} = 2*5^{1}\:+\:4*5^{0} = 14_{10}
$$
- 711<sub>6</sub>

<span style="color:red">This is a trick question!</span> This number is in `base 6`, and the digits are only `0, 1, 2, 3, 4, 5`. Thus, `7` cannot exist!
There is no solution to this

# Converting from Decimal to any Base
Using Division.
20 divided by 8, can be re-written as follows:
$$
\frac {20} 8 \implies 20 = 8(2) + 4
$$
In other words, 8 goes into 20 two times and leaves a remainder of 4
Where `2` is the quotient, `8` is the divisor, and `4` is the remainder
<span style="color:red">Note</span> - the remainder must always be less than the divisor (in this case, 8).

---
Consider 167<sub>10</sub>. Convert to Base 8:
(Step 1: 167 / 8 = 20 R 7 ) Note, the `7` is the remainder for 8<sup>0</sup>
$$
167_{10} = 8(20)+7
$$
(Step 2: with the previous quotient, divide by 8 again: 20 / 8 = 2 R 4 )
Note, the `4` is the remainder for 8<sup>1</sup>
$$
20_{10} = 8(2) + 4
$$
(Step 3: with the previous quotient, divide by 8 again: 2 / 8 = 0 R 4 )
Note, the `2` is the remainder for 8<sup>2</sup>
Once our quotient reaches `0`, stop
$$
2_{10} = 8(0) + 2
$$
Thus, just take the remainders from before to get the final number. However, the remainder where our quotient is `0` (remainder is 2 above) would be the Most Significant Digit (first number on the left)
$$
\therefore 167_{10} = 247_{8}
$$
---
## Practice - Convert to Binary
- 25<sub>10</sub>
$$
25_{10} = 2(12) + 1
$$
$$
12_{10} = 2(6) + 0
$$
$$
6_{10} = 2(3) + 0
$$
$$
3_{10} = 2(1) + 1
$$
$$
1_{10} = 2(0) + 1
$$
$$
\therefore 25_{10} = 11001_{2}
$$
- 75<sub>10</sub>

$$
75_{10} = 2(37) + 1
$$
$$
37_{10} = 2(18) + 1
$$
$$
18_{10} = 2(9) + 0
$$
$$
9_{10} = 2(4) + 1
$$
$$
4_{10} = 2(2) + 0
$$
$$
2_{10} = 2(1) + 0
$$
$$
1_{10} = 2(0) + 1
$$
$$
\therefore 75_{10} = 1001011_{2}
$$
- 23<sub>10</sub>

$$
23_{10} = 2(11) + 1
$$
$$
11_{10} = 2(5) + 1
$$
$$
5_{10} = 2(2) + 1
$$
$$
2_{10} = 2(1) + 0
$$
$$
1_{10} = 2(0) + 1
$$
$$
\therefore 23_{10} = 10111_{2}
$$
- 137<sub>10</sub>

$$
137_{10} = 2(68) + 1
$$
$$
68_{10} = 2(34) + 0
$$
$$
34_{10} = 2(17) + 0
$$
$$
17_{10} = 2(8) + 1
$$
$$
8_{10} = 2(4) + 0
$$
$$
4_{10} = 2(2) + 0
$$
$$
2_{10} = 2(1) + 0
$$
$$
1_{10} = 2(0) + 1
$$
$$
\therefore 75_{10} = 10001001_{2}
$$
---
## Practice - Convert to another Base
- 501<sub>10</sub> to Octal (Base 8)
$$
501_{10} = 8(62) + 5
$$
$$
62_{10} = 8(7) + 6
$$
$$
7_{10} = 8(0) + 7
$$
$$
\therefore 501_{10} = 765_{8}
$$
- 431<sub>10</sub> to Hexadecimal (Base 16)
$$
431_{10} = 16(26) + 15
$$
$$
26_{10} = 16(1) + 10
$$
$$
1_{10} = 16(0) + 1
$$
$$
\therefore 431_{10} = (1)_{16}(10)_{16}(15)_{16} = (1AF)_{16}
$$
---
- 25.6875<sub>10</sub> to Binary (Base 2)
Since we have digits past the radix point (i.e., fractions), we'll need to split up into two parts: calculating the whole numbers (as we've previously been doing) and calculating the fractional part:

First, whole numbers (as we've done earlier):
- 25<sub>10</sub>
$$
25_{10} = 2(12) + 1
$$
$$
12_{10} = 2(6) + 0
$$
$$
6_{10} = 2(3) + 0
$$
$$
3_{10} = 2(1) + 1
$$
$$
1_{10} = 2(0) + 1
$$
$$
\therefore 25_{10} = 11001_{2}
$$
Then, work on the fraction:
- 0.6875<sub>10</sub> 
Take the fraction (0.6875<sub>10</sub>) and multiply it with the base we're converting to (here, we want to convert to Binary, so `b = 2`)
Our first result is 0.6875<sub>10</sub> here (to the left of the radix point) is important, as this will be the Most Significant Digit of our converted number. 
$$
0.6875_{10}*2 = 1.375
$$
We do the same steps (take only the fraction - the digits past the radix point - and ignore any whole numbers) and we get 0.75<sub>10</sub>. Keep track of the `0` here.
$$
0.375_{10}*2 = 0.75
$$
$$
0.75_{10}*2 = 1.5
$$
Once we get `0` past the radix point, then we've gotten our Least Significant Digit and we stop here.
$$
0.5_{10}*2 = 1.0
$$

$$
\therefore 0.6875_{10} = 0.1011_{2}
$$
Now, we can just combine the results:
$$
\therefore 25.6875_{10} = 11001.1011_{2}
$$
---
- Convert 113<sub>10</sub> to Base 8
$$
113_{10} = 8(14) + 1
$$
$$
14_{10} = 8(1) + 6
$$
$$
1_{10} = 8(0) + 1
$$
$$
\therefore 113_{10} = 161_8
$$
- Convert 625<sub>10</sub> to Base 16
$$
625_{10} = 16(39) + 1
$$
$$
39_{10} = 16(2) + 7
$$
$$
2_{10} = 16(0) + 2
$$
$$
\therefore 625_{10} = 271_8
$$
---
Will be skipping the steps here - just question + answer:
- Convert 91<sub>16</sub> to Base 2 = 10010001<sub>2</sub>
- Convert 0.8125<sub>10</sub> to Base 2 = 0.1101<sub>2</sub>
- Convert 0.6875<sub>10</sub> to Base 2 = 0.1011<sub>2</sub>
- Convert 0.328125<sub>10</sub> to Base 8 = 0.25<sub>8</sub>
- Convert 0.2<sub>10</sub> to Base 6 = 0.11111111...<sub>6</sub> (0.1 repeating, base 6)

--- 
# Converting from one base to another
Assume that neither number is a decimal:
$$
b_1 = b_2 \neq 10
$$
However, say one base is a power of another base:
$$
b_2 = b_1\:^n
$$
(E.g., is b<sub>2</sub> = 8 and b<sub>1</sub> = 2, then n = 3)
Then we could use a shortcut.

---
- Convert 246<sub>8</sub> into base 2:
Since the bases are powers of each other, we can use the shortcut
Simply take each digit from the number, treat it as a decimal, and convert each digit into the desired base.
But maintain the number of digits as `n`. Here, since `n` is 3, our converted number must be 3 digits.
$$
2_8 = 010_2
$$
$$
4_8 = 100_2
$$
$$
6_8 = 110_2
$$
Just remove the most significant zero if needed.
$$
\therefore 246_{8} = 010_2\:100_2\:110_2\: = 10100110_2
$$
- Convert A21<sub>16</sub> into base 2:
$$
A_{16} = 10_{10} = 1010_2
$$
$$
2_{16} = 2_{10} = 0010_2
$$
$$
1_{16} = 1_{10} = 0001_2
$$
$$
\therefore A21_{16} = 1010_2\:0010_2\:0001_2\: = 101000100001_2
$$

Note, if we start with a number (say in base 2) and want to convert to a higher base (say base 8), then, if the two bases are still powers of one another, you can follow the shortcut, but work backwards (i.e., instead of converting each digit into an n-digit number of the new base, group the existing number with a lower base into groups of n-digits)