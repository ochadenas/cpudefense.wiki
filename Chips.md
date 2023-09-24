In **Chip Defense**, logical circuits (*chips*) are the basic defense against the attackers. They apply some kind of mathematical operation on the attacking numbers, hopefully reducing their strength or taking them out of play.

The available chips are:

* SUB (subtract)
* SHR (shift right)
* ACC (accumulator)
* MEM (memory).

In addition, you may encounter these unwanted chips:

* ADD (add)
* SHL (shift left)

```mermaid
graph TD;
    SUB
    SHR
    ACC
    MEM
    ADD
    SHL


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


```
