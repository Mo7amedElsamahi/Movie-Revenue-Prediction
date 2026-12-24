GUI FOLDER - MOVIE REVENUE PREDICTION
======================================

Files:
- Movie_GUI.ipynb: Gradio web interface for movie revenue prediction
- Train_Data.csv: Training data (4242 samples, 30 features) from Member 5
- gb_pipeline.pkl: Trained pipeline (generated when notebook runs)

HOW TO RUN:
1. Open Movie_GUI.ipynb in Google Colab
2. Run all cells in order
3. The Gradio interface will launch with a public share link
4. Enter movie details and get revenue predictions

REQUIREMENTS SATISFIED:
- Bonus B2: Simple App / GUI (+2 points)
- Uses Gradient Boosting Regressor from our regression comparison
- Allows users to input/pick new movie features
- Shows predicted box office revenue

MODEL USED:
- Gradient Boosting Regressor (n_estimators=100, learning_rate=0.1, max_depth=3)
- Test results: MAE 1.0786, MSE 2.3359, RMSE 1.5284, R2 0.5203
- Trained on log_revenue target (trains in ~1 second, loads instantly from pkl)
- Features: budget, runtime, genres, language, production companies/countries, director, cast, collection status
- Preprocessing: StandardScaler (numerical) + OneHotEncoder (categorical) + passthrough (genre binaries)

NOTE: SVR was the best overall model (R2 0.5406) but takes 17+ minutes to train
in Colab due to the 10,628 one-hot encoded features. Gradient Boosting gives
nearly the same performance (R2 0.5203) while training in about 1 second.

INPUT FEATURES:
1. Production Budget (USD) - number input
2. Runtime (minutes) - slider 60-220
3. Part of Film Series - checkbox
4. Genres - checkbox group (20 genres)
5. Original Language - dropdown
6. Spoken Languages - dropdown
7. Production Countries - dropdown
8. Production Companies - dropdown
9. Director - dropdown
10. Top Cast - dropdown

OUTPUT:
- Predicted box office revenue in USD

NOTE: The model predicts log_revenue and exponentiates for display.
The training data uses log(1+budget) for budget feature.
