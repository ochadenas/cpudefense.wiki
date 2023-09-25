The SUB chip is the most basic of all chip types. In every level, you will almost certainly need at least one of those.

The chip starts as **SUB 1**. Each time it operates on an attacker, it subtracts 1 from the attacker's value. Because there are no negative numbers in this game, an attacker with value 0 just disappears, and its [information](Information) is credited on the score board.


```mermaid
graph LR;
    none1( )
    sub1(SUB 1)
    sub2(SUB 1)
    sub3(SUB 1)
    none2( ) 

    none1--10-->sub1--01-->sub2--00-->sub3--gone-->none2

    classDef general stroke:#79D5FF,stroke-width:4px;
    classDef SUB stroke:#07DD00,stroke-width:4px;
    classDef none stroke:#07DD00,stroke-width:0px;
    class sub1,sub2,sub3,sub4 SUB
    class none1,none2 none
```

Each upgrade of the SUB chip increases its number. A SUB 2 chip subtracts 2 from the attacker's value, and so forth.
```mermaid
graph LR;
    none1( )
    sub1(SUB 2)
    sub2(SUB 2)
    none2( ) 

    none1--11-->sub1--01-->sub2--gone-->none2

    classDef general stroke:#79D5FF,stroke-width:4px;
    classDef SUB stroke:#07DD00,stroke-width:4px;
    classDef none stroke:#07DD00,stroke-width:0px;
    class sub1,sub2,sub3,sub4 SUB
    class none1,none2 none
```


