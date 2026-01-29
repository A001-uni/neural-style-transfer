Neural Style Transfer
A TensorFlow implementation of neural style transfer using VGG19 to blend the content of one image with the artistic style of another.
Overview
This project implements the neural style transfer algorithm that combines the content of one image with the style of another using deep convolutional neural networks. It uses a pre-trained VGG19 model to extract features and iteratively optimizes a generated image.
Features

Uses VGG19 pre-trained on ImageNet for feature extraction
Extracts content features from deeper layers (block5_conv2)
Extracts style features from multiple layers (block1-5_conv1)
Gram matrix computation for style representation
Adam optimizer for efficient gradient descent
Real-time visualization of the style transfer process

Requirements
See requirements.txt for full dependencies. Main requirements:

Python 3.7+
TensorFlow 2.x
NumPy
Matplotlib
Pillow

Installation

Clone this repository:

bashgit clone 
cd neural-style-transfer

Install dependencies:

bashpip install -r requirements.txt
Usage

Prepare your images:

Place your content image (the image you want to stylize)
Place your style image (the artwork/style you want to apply)


Update the image paths in the notebook:

pythoncontent_path = "path/to/your/content/image.jpg"
style_path = "path/to/your/style/image.jpg"

Run the Jupyter notebook:

bashjupyter notebook art_regen_.ipynb

Adjust hyperparameters if needed:

max_dim: Maximum dimension for images (default: 512)
iterations: Number of optimization steps (default: 1000)
alpha: Content weight (default: 10)
beta: Style weight (default: 40)
learning_rate: Adam optimizer learning rate (default: 5.0)



How It Works

Feature Extraction: VGG19 extracts features from both content and style images
Content Loss: Measures difference between content features of generated and content images
Style Loss: Measures difference between Gram matrices (style representations) of generated and style images
Optimization: Uses gradient descent to minimize total loss (weighted sum of content and style losses)
Output: Generated image that preserves content structure while adopting style patterns

Parameters
You can tune these parameters to get different results:

Content Weight (alpha): Higher values preserve more content structure
Style Weight (beta): Higher values apply more style patterns
Learning Rate: Controls optimization speed (too high = unstable, too low = slow)
Iterations: More iterations = more refined result (diminishing returns after ~500)

Results
The notebook displays progress every 100 iterations and saves the final stylized image as stylized_image.png.
Tips

Start with lower resolution (max_dim=256) for faster experimentation
Usually 200-500 iterations are sufficient for good results
If output looks noisy/chaotic, reduce the learning rate
Try different style/content weight ratios for different effects

Credits
Based on the neural style transfer algorithm from:

Gatys, Leon A., Alexander S. Ecker, and Matthias Bethge. "A neural algorithm of artistic style." (2015)

License
MIT License - feel free to use and modify for your projects!
Contributing
Pull requests are welcome! For major changes, please open an issue first to discuss what you would like to change.