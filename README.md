# Image Captioning Project

This project implements an image captioning model using PyTorch. It leverages a pre-trained **Convolutional Neural Network (CNN)**, specifically ResNet50, as an encoder to extract feature vectors from images. These features are then fed into a **Long Short-Term Memory (LSTM)** network, which acts as a decoder to generate descriptive captions. The model is trained on the Flickr8k dataset.

## How to Run

1.  **Install Dependencies:**
    Install the required Python libraries using the provided requirements file:
    ```
    pip install -r requirements.txt
    ```

2.  **Run the Script:**
    Simply execute the notebook script. The script is designed to automatically download and prepare the Flickr8k dataset.

    The notebook will then proceed to train the model and display generated captions for sample images.