The SHL chip is an undesired chip that buffs the attackers instead of trying to kill them or reducing their strength. You definitely want to get rid of it.

## Operation
It does the opposite of the [SHR chip](https://github.com/ochadenas/cpudefense/wiki/SHR). Each time it operates on an attacker, it appends a number of zeroes (0s) equivalent to the chip's value to the right of the attacker (in other words, shifting its bits to the left by as many times as the chip's value while keeping them intact).\
The operation can lead to the increase of the attacker's length and the amount of [information](https://github.com/ochadenas/cpudefense/wiki/Information) you get from destroying it.

```mermaid
graph LR;
    none1( )
    shl1(SHL 1)
    shl2(SHL 1)
    shl3(SHL 2)
    none2( ) 
    none3( )
    shl4(SHL 1)
    shl5(SHL 1)
    shl6(SHL 2)
    none4( ) 

    none1--1-->shl1--10-->shl2--0100-->shl3--01_0000-->none2

    none3--0101-->shl4--1010-->shl5--01_0100-->shl6--0101_0000(x50)-->none4

    classDef general stroke:#79D5FF,stroke-width:4px;
    classDef SHL stroke:#BA0600,stroke-width:4px;
    classDef none stroke:#FFFFFF,stroke-width:0px;
    class shl1,shl2,shl3,shl4,shl5,shl6 SHL
    class none1,none2,none3,none4 none
```

## Removal
You need to pay some information to get rid of unwanted chips like this.

There is a hero called **Jack Kilby** who can reduce the number of unwanted chips appearing at the start of most levels, and **Margaret Hamilton** reduces the costs of getting rid of them.