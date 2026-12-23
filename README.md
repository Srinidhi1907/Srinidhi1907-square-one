# IITG.ai Square One recruitment task: chess Elo prediction

**Name :** Srinidhi

**Roll No :** 260121048

# Overview
This model predicts the Elo ratings of black and white players in a chess game.

# The steps I took
- **Data cleaning :** I cleaned the files which contained duplicates, missing values, placeholders, same text written differently etc.
- **EDA :** I took a look at the data before creating a model to know what to include. Castling showed an increase with the increase in player's ratings.
- **Features :** I added features like no of moves, time control, captures, checks, castling, early openings etc.
- **Model:** I used HistGradientBoostingRegressor model with 80% of data for training and 20% for validation.

# Results
|step|MAE|
|---|---|
| Basic move features | 219 |
| + opening features | 193 |
| Final model (validation) | 187.4 |
| Kaggle public score | 203 |
