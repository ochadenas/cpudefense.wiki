In **Chip Defense**, logical circuits (*chips*) are the basic defense against the attackers. Most of them apply some kind of logical or mathematical operation on the attacking numbers, hopefully reducing their strength or taking them out of play. Some have special abilities like speeding up other chips or slowing attackers down.

Each chip can act on an attacker that is within its range, but only one at a time. The chips have a certain _recharge time_ (except for the resistor (R)), before they can operate again. On the other hand, if they are fast enough, they can even hit the same attacker more than once. _(Of course, this is not how actual computers work. Chip Defense is only a game.)_

The available chips are:

* [SUB (subtract)](SUB)
* [SHR (shift right)](SHR)
* [ACC (accumulator)](ACC)
* [MEM (memory)](MEM)
* [CLK (clock)](CLK)
* [R (resistor)](R (Resistor))

In addition, you may encounter these unwanted chips:

* [ADD (add)](ADD)
* [SHL (shift left)](SHL)
* [NOP (no operation)](NOP)
* [SPLT (split)](SPLT)
* [DUP (duplicate)](DUP)

```mermaid
graph TD;
    SUB
    SHR
    ACC
    MEM
    CLK
    ADD
    SHL
    NOP
    DUP
    SPLT

    classDef general stroke:#79D5FF,stroke-width:4px;
    classDef sub stroke:#07DD00,stroke-width:4px;
    class SUB sub
    classDef shr stroke:#649DF3,stroke-width:4px;
    class SHR shr
    classDef mem stroke:#774CC3,stroke-width:4px;
    class MEM mem
    classDef acc stroke:#FFEB3B,stroke-width:4px;
    class ACC acc
    classDef add stroke:#E6410F,stroke-width:4px;
    class ADD add
    classDef shl stroke:#BA0600,stroke-width:4px;
    class SHL shl
    classDef clk stroke:#FF973B,stroke-width:4px;
    class CLK clk
    classDef nop stroke:#FAD7CD,stroke-width:4px;
    class NOP nop
    classDef dup stroke:#F17003,stroke-width:4px;
    class DUP dup
    class SPLT dup
```

Chips can be upgraded to become more powerful. For example, the SUB 2 chip subtracts two from the attacker, the SHR 2 chip shifts right by two, a CLK 2 ticks faster, and the upgraded ACC chip performs a different operation. Buying and upgrading requires information according to the [table of cost of chips and upgrades](Cost-of-Chips-and-Upgrades).
