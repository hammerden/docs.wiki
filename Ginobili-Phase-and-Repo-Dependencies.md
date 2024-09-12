# Training Phase
This phase is before the actual game or season starts. This is also the phase when all the game within the day is finished. The model will be trained from the new data of the finished games within the day. 


```mermaid
flowchart LR
    GMD1[go module]
    DB[(MongoDB)]
    M((Model)):::mclass
    classDef mclass fill:#f96
    S[Repo: nba-game-scraper]

    NBA --> S
    GDS --> DB --> Trainer --> M
    S -.-> GMD1

    subgraph GDS["Repo: nba-game-saver"]
    direction TB
    GMD1
    end
```


# Inference Phase
It happens when there is an actual game to predict the outcome (winner, handicap, etc.)

```mermaid
flowchart LR
    GMD1[go module]
    P[Prediction]:::pclass
    classDef pclass fill:#FFD700
    M((Model)):::mclass
    classDef mclass fill:#f96
    S[Repo: nba-game-scraper]

    subgraph A["Repo: nba-game-predictor"]
    GMD1
    end
     
    M --> A
    NBA --> S -.-> GMD1
    A --> P

```

# Repos

- **nba-game-predictor** - input the cleansed/reduced data to the model and generate a prediction
- **nba-game-scraper** - scrapes and clean. Scrapes NBA game URL clean the raw html data and trim to data that is needed. Will be used as go module dependency before saving to DB and during live game scraping
- **nba-game-saver** - saves data processed by nba-game-scraper to DB