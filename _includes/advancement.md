```mermaid
graph LR
    S("`**Scrimmages**
    _Practice Only_`")
    LM("`**League Meets**
    _Matches Only_`")
    LT("`**League Tournament**
    _Matches + Judging_`")
    FL("`**Florida Championship**`")
    FC("`**_FIRST_ Championship**
    _Houston, TX_`")
    PE("`**Premier Events**
    _Around the world_`")

    S ~~~ LM
    LM -->|Ranking| LT
    LT -->|Advances| FL
    FL -->|Advances| FC
    FL -->|Advances| PE
```
