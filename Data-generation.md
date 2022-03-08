## Wave data representation

3-dimensional tensor with shape `(NUM_FRAMES, FRAME_HEIGHT, FRAME_WIDTH)`

## Generating data

To create datasets that simulate various wave types, use `src/data/make_dataset.py`

```bash
python src/data/make_dataset.py OUTPUT_FILEPATH IMAGE_DIMENSION NUM_FRAMES DURATION
```
*Example:* (Chun-Wei Update: No need to specify duration anymore. Constant time step is used now)
```bash
python src/data/make_dataset.py "./data/processed/wave_sine.npy" 64 200
```


## Loading data

An outputted file, `wave_sine.npy`, can be loaded and indexed as follows:

```python
wave_data = np.load('wave_sine.npy', allow_pickle=True)

# Get the 2-dimensional array of height values when time t=0 (first frame in sequence)
first_frame = wave_sine[0, :, :]
```

## Contributing
`make_dataset.py` references functions from other files in the `src/data` module to create and save a data file as output.
```python
import src.data.wave_advection_diffusion as advection_diffusion
import src.data.wave_CFD as cfd

# Example: creating sequence for advection diffusion wave
data = advection_diffusion.create_wave() # supply required arguments
```

See below for details on each of these wave types.

*Note: the data processing of train_X and train_Y will be handled by the conv_LSTM.*

## Wave type definitions
#### Diffusion Advection
TODO: Add description 

#### Shallow
TODO: Add description


