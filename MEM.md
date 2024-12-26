The MEM (memory) chip stores a value in the computer's RAM. Within this game, this simply means that the attacker is swallowed, no matter what its number is.

This makes the MEM chip quite powerful, but there are three drawbacks:
1. The recharge of MEM chip must be triggered manually ([tap](Tapping) the chip).
2. The MEM chip has a long recharge time (compared to other chips).
3. Wandering coins are completely immune to MEM chips. ( That's false (at least in version 1.50). It makes the internal value of coins to 0. So, MEM + SUB 1 would be enough. )

At least the second issue can be mended using [CLK](CLK) chips, but beware of the additional heat that this will generate.

Once an attacker has been saved in the MEM chip, it is occupied. This is indicated by a little white rectangle inside the chip. An occupied MEM chip does not store any new attackers. The MEM chip must be reactivated manually by tapping it (this _clears the memory_). The recharge time starts after tapping.

```mermaid
graph LR;
    none1( )
    mem(MEM)
    none2( ) 

    none1--1101-->mem--gone-->none2

    classDef mem stroke:#774CC3,stroke-width:4px;
    class mem mem
```

## Upgrades

An upgraded MEM chip can hold more than one value. The number of available and occupied slots are shown by white indicators within the chip. The values must stil be cleared one-by-one, and the chip must be given time to cool down between. You can tell from the thick white frame that you should tap on it.

MEM upgrades are enabled by a special [hero](Hero), Gottfried Wilhelm Leibniz. Each level of Leibniz will increase the maximal upgrade level, up to a limit of 4 slots.
