The SHR chip shifts the whole number one digit to the right. The rightmost digit "falls off" and is discarded. At the same time, 0 is pushed in from the left.

```mermaid
graph LR;
    none1( )
    shr1(SHR 1)
    shr2(SHR 1)
    shr3(SHR 1)
    none2( ) 

    none1--11-->shr1--01-->shr2--00-->shr3--00-->none2

    classDef shr stroke:#649DF3,stroke-width:4px;
    class shr1,shr2,shr3 shr
    classDef none stroke:#07DD00,stroke-width:0px;
    class none1,none2 none
```

As can be seen in the diagram, a value of 00 remains 00. The SHR chip is not able to take an attacker out, you will need a [SUB](SUB) chip to get rid of it.

The upgraded SHR chips shift by 2 or more bits:

```mermaid
graph LR;
    none1( )
    shr1(SHR 2)
    shr2(SHR 2)
    shr3(SHR 2)
    none2( ) 

    none1--1110-->shr1--0011-->shr2--0000-->shr3--0000-->none2

    classDef shr stroke:#649DF3,stroke-width:4px;
    class shr1,shr2,shr3 shr
    classDef none stroke:#07DD00,stroke-width:0px;
    class none1,none2 none
```

## Equivalence with division

Shifting by one bit is equivalent to dividing by 2. Why?

In our usual (decimal) number system, multiplication by 10 is quite easy. 315 x 10 equals 3150, you just have to append 0. Similarily, dividing means cutting off the last digit: 315 / 10 is 31, if the remainder is discarded. In binary representation, the base is not 10 but 2. So just append 0 to multiply by 2, and cut off the last digit to divide by 2. Depending on the digit shoved out, the remainder is either 1 or 0.

Example:
| binary | decimal |
|---|---|
| 1110 | 14 |
| 0111 |  7 |
| 0011 |  3 (remainder 1)|
| 0001 |  1 (remainder 1)|
| 0000 |  0 (remainder 1)|

This makes the SHR chip really powerful against attackers with high values.
