The ADD chip is an undesired [chip](https://github.com/ochadenas/cpudefense/wiki/Chips) that buffs the [attackers](https://github.com/ochadenas/cpudefense/wiki/Attackers) instead of trying to kill them or reducing their strength. You definitely want to get rid of it.

## Operation
It does the exact opposite of the [SUB chip](https://github.com/ochadenas/cpudefense/wiki/SUB). Each time it operates on an attacker, it adds its own value to the attacker's value, which can increase the attacker's length and the amount of [information](https://github.com/ochadenas/cpudefense/wiki/Information) you get from destroying it.

```mermaid
graph LR;
    none1( )
    add1(ADD 1)
    add2(ADD 2)
    add3(ADD 1)
    none2( ) 

    none1--01-->add1--10-->add2--0100-->add3--0101-->none2

    classDef general stroke:#79D5FF,stroke-width:4px;
    classDef ADD stroke:#E6410F,stroke-width:4px;
    classDef none stroke:#FFFFFF,stroke-width:0px;
    class add1,add2,add3 ADD
    class none1,none2 none
```

## Removal
You need to pay some information to get rid of unwanted chips like this.

There is a hero called **Jack Kilby** who can reduce the number of unwanted chips appearing at the start of most levels, and **Margaret Hamilton** reduces the costs of getting rid of them.