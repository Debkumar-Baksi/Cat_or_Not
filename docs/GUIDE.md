# Developer Guide

## How the Code Works
The project consists of a Flask web application that serves a machine learning model for image classification. Images uploaded by users are saved locally to the static upload folder, preprocessed to match the input specifications of the model, and then evaluated by a pre-trained Convolutional Neural Network (CNN).

## Main Modules and Functions

### `app.py`
- **Flask Web Server**: Initializes the Flask application and loads the `cat_model.h5` model.
- **`index()`**: Handles GET and POST requests for the root route. Saves uploaded files to `static/uploads`, resizes and normalizes the image, and runs model prediction to return binary results ("Cat" or "Not Cat").

### `cat_classifier.py`
- **`clean_directory(directory)`**: Walks through a specified directory and verifies that all files can be successfully opened as images using PIL, deleting invalid files.
- **Model Definition**: Constructs a Sequential CNN containing a `Conv2D` layer, a `MaxPooling2D` layer, a `Flatten` layer, and two `Dense` layers (with a sigmoid output for binary classification).
- **Training Pipeline**: Uses `ImageDataGenerator` with data rescaling to stream training and validation data from disk, compiles the model with the Adam optimizer and binary crossentropy loss, fits the model over 20 epochs, and saves the result to `cat_model.h5`.

### `delete_file.py`
- Utility script that removes a specified number of files (default 3326) from the `dataset/train/not_cats` folder.

### `img_counter.py`
- Utility script that counts and prints the total number of valid image files across the training and validation split directories (`dataset/train/cats`, `dataset/train/not_cats`, `dataset/val/cats`, `dataset/val/not_cats`).

## Configuration
- Target image dimensions for model input and preprocessing: `64x64` pixels with 3 color channels.
- Model compilation uses the `adam` optimizer and `binary_crossentropy` loss function.
- Uploaded files are stored in `static/uploads`.

## Inputs and Outputs
- **Inputs**: 
  - User-uploaded image files via the web interface form (accepted formats include standard image types).
  - Training and validation image datasets organized into `dataset/train/` and `dataset/val/` directories containing `cats/` and `not_cats/` subdirectories.
- **Outputs**: 
  - Binary classification results displayed on the web interface ("Cat 🐱" or "Not Cat ❌").
  - Trained model file saved as `cat_model.h5`.
