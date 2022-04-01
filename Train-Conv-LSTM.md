# Pipeline
1. Create or load data set
2. Data augmentation and processing
3. Prepare dataloader
4. Initialize Conv-LSTM model
5. Setup optimizer and loss function
6. Load pre-trained model (if it exists)
7. Train (automatically save the model with best validation loss)
8. Show train history
9. Make Prediction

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
<img width="1083" alt="run_log" src="https://user-images.githubusercontent.com/17584164/161201364-6880ed8b-6601-4bdb-ab78-2dc8ed83a98b.png">

(if image cannot display, check ./fluid-surface-estimation/reports/figures.run_log.png)

# 3 Epoch training history
![3epoch_train](https://user-images.githubusercontent.com/17584164/161201077-851d10ab-8279-452d-986c-caaa12f3e0aa.png)

# 3 Epoch Prediction

![3epoch_predict_1](https://user-images.githubusercontent.com/17584164/161201116-c3568571-a0f4-4a5a-b31e-cc802c1b5bfc.png)

![3epoch_predict_2](https://user-images.githubusercontent.com/17584164/161201126-f5c3c68b-a540-4dd0-a082-b0f55525889a.png)

![3epoch_predict_3](https://user-images.githubusercontent.com/17584164/161201139-b8d90116-7c74-4fe4-ba25-ed08e441de1a.png)

![3epoch_predict_4](https://user-images.githubusercontent.com/17584164/161201151-fb3e371e-6e80-4af1-9b38-86bdacdf5f5b.png)

![3epoch_predict_5](https://user-images.githubusercontent.com/17584164/161201163-28e2fcc9-1228-4760-8da4-d7edacc954a6.png)

