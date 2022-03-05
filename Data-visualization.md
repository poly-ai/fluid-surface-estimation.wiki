## Generating visualizations

To create visualizations from height sequences *(see the Data Generation wiki page)*, use `src/visualization/visualize.py`

```bash
python src/visualization/visualize.py DATA_FILEPATH OUTPUT_FILEPATH --three-dimensional
```

The `-t`, or `--three-dimensional` option takes a boolean and defaults to `0` for a 2D visualization.

*Example:*
```bash
# Create dataset
python src/data/make_dataset.py "./data/processed/wave_sine.npy" 64 200 5

# Create 2D visualization
python src/visualization/visualize.py data/processed/wave_sine.npy animations/wave_sine_2D.mp4 --three-dimensional 0

# Create 3D visualization
python src/visualization/visualize.py data/processed/wave_sine.npy animations/wave_sine_3D.mp4 --three-dimensional 1
```

<img src='https://github.com/poly-ai/fluid-surface-estimation/blob/main/images/sine_2D.png' alt='2D sine wave' height='200px'/>
<img src='https://github.com/poly-ai/fluid-surface-estimation/blob/main/images/sine_3D.png' alt='3D sine wave' height='200px'/>

## Contributing
`visualize.py` references functions from `src/visualize/create_animation.py` to create and save animations.

```python
import src.visualization.create_animation as animation

# Example: creating 3D animation
animation.create_3D_animation(data, output_filepath)
```


