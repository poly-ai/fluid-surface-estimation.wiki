# Pipeline
1. Create or load data set
2. Data augmentation and processing
3. Prepare dataloader
4. Initialize Conv-LSTM model
5. Setup optimizer and loss function
6. Load pre-trained model (if it exists)
7. Train (automatically save the model with best validation loss)
8. Make Prediction

# Dataset
The dataset is either (1) create and save or (2) load from " ./fluid-surface-estimation/data/raw/<DATASET_FILENAME> " 

# Pre-trained Model
PRE_TRAINED_MODEL_DIR = " ./fluid-surface-estimation/models/ "

The pre-trained model is loaded from " ./fluid-surface-estimation/models/convLSTM/<PRE_TRAINED_MODEL_FILENAME> " 


# Saved Trained Model
After training, the model with best validation loss is saved to " ./fluid-surface-estimation/models/convLSTM/<SAVED_MODEL_FILENAME> "


# User-Specify parameters
bool CREATE_DATASET (True if dataset already exists)

string DATASET_FILENAME (Must specify if CREATE_DATASET is True)

bool USE_PRETRAINED_MODEL (True for stable training)

string PRE_TRAINED_MODEL_FILENAME (file of the pre-trained model)

string SAVED_MODEL_FILENAME (file to save the best trained model)

int NUM_EPOCHS (small value for test, > 1000 for real training)

# main.py running log
<img width="1078" alt="run_log" src="https://user-images.githubusercontent.com/17584164/161200459-230bf255-bbf5-4a1c-9c73-3ba2629582d3.png">
(if image cannot display, check ./fluid-surface-estimation/reports/figures.run_log.png)
