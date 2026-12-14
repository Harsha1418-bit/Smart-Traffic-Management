# Smart traffic signal timing

This Google Colab notebook uses YOLOv5s to count vehicles in traffic images and estimate a green-light duration for each image. It is an offline simulation.

## Run the notebook

1. Open [Google Colab](https://colab.research.google.com/) and upload `signal_calculation.ipynb`.
2. Run the installation cell, then the processing cell. Internet access is required for the model download.
3. When prompted, select a trusted ZIP containing traffic images. Use a fresh runtime for each batch to avoid mixing images from earlier runs.
4. Inspect the annotated images in `output_images/` and the printed signal summary. The file `signal_times.txt` contains one green duration per line in processing order.

## Timing example

The notebook assigns a weight of 2 to each car, 2.5 to a bus or truck, 1.5 to a motorcycle and 1 to a bicycle. It divides the total by three under the default settings, rounds up and limits the result to 10–60 seconds. For 18 cars and 2 buses the result is 14 seconds. Yellow lasts 5 seconds.

## Limitations

The notebook prioritizes filenames containing “amb”. It does not visually identify ambulances. Red times use only the images processed so far. The output is unsuitable for controlling real intersections.

## Credit

Original author **R Shruthi Yadav** · [Original notebook](https://github.com/Shruthi0719/Smart-Traffic-management-System/blob/main/signal_calculation.ipynb)
