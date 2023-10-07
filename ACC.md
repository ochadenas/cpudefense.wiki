# The Accumulator

The ACC chip takes two numbers and combines them. That means, it swallows the first attacker, waits for a second one, and then performs its action. You will notice that the chip changes to an "activated" state. It doesn't matter whether the two numbers come in on the same path or through two different links

Unlike other chips, the accumulator can only be upgraded twice. The operation performed depends on the upgrade:

* In its basic state, the ACC adds the two numbers.

* After the first upgrade, it performs a bitwise OR operation.

* After the second upgrade, it performs a bitwise AND operation.

```mermaid
graph LR;
    none1( )
    none2( )
    acc(ACC +)
    none3( ) 

    none1--1101-->acc--10011-->none3
    none2--0110-->acc

    classDef acc stroke:#649DF3,stroke-width:4px;
    class acc acc
    classDef none stroke:#07DD00,stroke-width:0px;
    class none1,none2,none3 none
```
