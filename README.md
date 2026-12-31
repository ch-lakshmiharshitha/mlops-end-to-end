# End-to-end MLOps pipeline

This lab trains a logistic regression classifier on scikit-learn's Iris dataset, validates it and saves a model and metrics.

The GitHub Actions workflow checks out the commit, sets up Python 3.11, installs dependencies, runs unit tests, trains, validates, predicts and uploads the model and metrics for 7 days.