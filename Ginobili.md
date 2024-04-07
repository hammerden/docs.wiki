# Ginobili

## What is it? 
data analytics tool that suggest the most probable winning bet for 
handicap bet in a live NBA game

## How it works?
1. fetches HTML from official NBA website live game
2. HTML data is tested against the known model
3. HTML data is transformed and persisted into redis
4. Analyzer keeps on reading from redis
5. After all games for the day are done, a cronjob will persist redis to mongoDB


```mermaid
graph RL;
    B((Live Game))--HTML-->C
    C[Transformer]--JSON-->D
    D[(DB)]-->E
    D-->F
    D-->G
    C--OBJ-->E[Analyzer G1]
    C--OBJ-->F[Analyzer G2]
    C--OBJ-->G[Analyzer G3]

    linkStyle default stroke:green
    linkStyle 0 stroke:blue
    linkStyle 1 stroke:blue
```


## Road Map

### Phase 1: Adhoc
This is an adhoc operations since we don't have the past games data yet in the database. 
When live games to DB is working, we don't need to do this anymore

```mermaid
graph RL;
    A((Finish Game))--HTML-->C
    C[Transformer]--JSON-->D
    D[(DB)]
    
    linkStyle 0 stroke:blue
    linkStyle 1 stroke:green
```

### Phase 2: Live Games
- Spawn automatically when there is a live game
- Compare past data to current data
- Recommend handicap bet

```mermaid
graph RL;
    A((Live Game))--HTML-->C
    C[Transformer]--JSON-->D
    D[(DB)]-->E
    C-->E[Analyzer]
    
    
    linkStyle 0 stroke:blue
    linkStyle 1 stroke:green
```
