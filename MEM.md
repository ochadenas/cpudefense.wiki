The MEM (memory) chip stores a value in the computer's RAM. Within this game, this simply means that the attacker is swallowed, no matter what its number is.

This makes the MEM chip quite powerful, but there are two drawbacks:


It is still undesired in the game, because it takes up one slot. Usually you want to get rid of it. 

An "upgraded" NOP chip (i.e. NOP 2 or NOP 3) must be "bought" two resp. three times to be removed. Apart from that, it does not act differently from a simple NOP chip.

```mermaid
graph LR;
    none1( )
    nop(NOP  )
    nop2(NOP 2)
    none2( ) 

    none1--1101-->nop--1101-->nop2--1101-->none2

    classDef nop stroke:#c0c0c0,stroke-width:4px;
    class nop,nop2 nop
```