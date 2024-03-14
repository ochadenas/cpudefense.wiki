The MEM (memory) chip stores a value in the computer's RAM. Within this game, this simply means that the attacker is swallowed, no matter what its number is.

This makes the MEM chip quite powerful, but there are tree drawbacks:
1. The recharge of MEM chip must be triggered manually ([tap](Tapping) the chip).
2. The MEM chip has a long recharge time (compared to other chips).
3. Wandering coins are completely immune to MEM chips.

At least the second issue can be mended using [CLK](CLK) chips, but beware of the additional heat that this will generate.

Once an attacker has been saved in the MEM chip, it is occupied. This is indicated by a thick line around the chip. An occupied MEM chip does not store any new attackers. The MEM chip must be reactivated manually by tapping it (this _clears the memory_). The recharge time starts after tapping.

```mermaid
graph LR;
    none1( )
    mem(MEM)
    none2( ) 

    none1--1101-->mem--gone-->none2

    classDef mem stroke:#774CC3,stroke-width:4px;
    class mem mem
```