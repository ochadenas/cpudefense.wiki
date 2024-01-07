The MEM (memory) chip stores a value in the computer's RAM. Within this game, this simply means that the attacker is swallowed, no matter what its number is.

This makes the MEM chip quite powerful, but there are two drawbacks:
1. The MEM chip takes a long time before it can operate again.
2. Wandering coins are completely immune to MEM chips.

At least the first issue can be mended using CLK chips, but beware of the additional heat that this will generate.

```mermaid
graph LR;
    none1( )
    nop(MEM)
    none2( ) 

    none1--1101-->mem--_gone_-->none2

    classDef mem stroke:#c0c0c0,stroke-width:4px;
    class MEM mem
```