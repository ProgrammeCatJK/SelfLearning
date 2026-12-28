# Convolutional Neural Network (CNN)

## Application
- Pattern recognition

## How it works
### Convolution
- A 3×3 filter slides across the image until it reaches the end.
- The output is an array of numbers showing how closely each part of the image matches the filter.
- More filters with different shapes (patterns) can be added.

### Pooling and layers
| Layer | What happens |
|---|---|
| First | Combines the array outputs of the filters |
| Second | Deeper, more abstract filters (door, window); the output is still an array |
| nth | More filters can be added, which determine what is shown or recognised |
