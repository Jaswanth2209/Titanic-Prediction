# Titanic-Prediction
A ML(machine-learning) project for the Kaggle Titanic competition. It explodes passenger features, builds a preprocessing workflow, also uses Logistic Regression, and creates a Kaggle Submission file.

## Project contents
- titanic_model.ipynb — end-to-end analysis, preprocessing, model comparison, validation, and submission generation.
- requirements.txt — Python dependencies.
- .gitignore — excludes local datasets, generated submissions, and notebook/runtime files.
  
## Dataset
Download the train.csv and test.cv from the Kaggle Titanic competition and place them inside notebook. The datasets were not included in this repository.
In Google Colab, the notebook prompts you to upload both files if they are not already present. Locally, place the files in the notebook's working directory.

## Run
pip install -r requirements.txt
jupyter notebook titanic_model.ipynb
Run the notebook from top to bottom. It creates submission.csv with the required PassengerId and Survived columns.

## Approach
1.Engineer's Familysize feature.
2.Create a stratified 80/20 validation split.
3.Impute missing numeric/Categorical values and encode categories inside a scikit-learn Pipeline, preventing validation leakage.
4.Inspect the selected model with a classification report and confusion matrix; optionally run stratified 5-fold cross-validation.
5.Refit the selected model on all labelled training rows and generate Kaggle test predictions.

## Evaluation
The notebook reports local validation and cross-validation metrics. Kaggle computes the leaderboard accuracy from the hidden labels for the test set. A local validation score is not the same as a Kaggle leaderboard score.

## Notes
- This is a baseline project, not a claim of a particular leaderboard rank or score.
- The Kaggle data files and generated submission.csv are excluded from version control by .gitignore.
