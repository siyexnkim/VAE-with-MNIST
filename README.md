# VAE-with-MNIST

This repository contains an implementation of a Variational Auto-Encoder (VAE) using TensorFlow and Keras. The model is trained on the MNIST digit dataset to perform image generation and latent space visualization.

Project Overview: A Variational Auto-Encoder is a generative model that learns the underlying probability distribution of input data. Unlike traditional Auto-Encoders, VAEs map inputs to a continuous latent space, making them highly effective for generating new data and interpolating between different features.

Tech Stack
 - Language: Python
 - Framework: TensorFlow, Keras
 - Libraries: NumPy, Matplotlib

Model Architecture
1. Encoder
   The Encoder maps the input image (28x28x1) to a latent distribution, outputting the mean(z_mean) and the logarithm of the variance (z_log_var).
   - Layers: Conv2D > Conv2D > Flatten > Dense
   - Sampling Layer: Uses the Reparameterization Trick to sample a latent vector z, allowing the
     model to remain differentiable for backpropagation.
   
2. Decoder
   The Decoder takes the sampled latent vector and reconstructs the original image.
   - Layers: Dense > Reshape > Conv2DTranspose > Conv2DTranspose > Conv2DTranspose(Sigmoid activation)

3. Loss Function
   The model is optimized by minimizing the sum of two loss components:
   - Reconstruction Loss: Measures how well the output resembles the original image(Binary Cross-Entropy).
   - KL Divergence Loss: Regularizes the latent space by making the learned distribution close to a standard normal distribution.

Visualizations
The notebook includes built-in functions for analyzing the model's performance:
   - Binarized MNIST: Preview of the preprocessed dataset.
   - Latent Space Clusters: A 2D scatter plot(plot_label_clusters) that visualizes how the model groups different digits in the latent space.

Getting Started
1. Clone the repository: git clone https://github.com/your-username/your-repository-name.git
2. Install dependencies: pip install tensorflow numpy matplotlib
3. Run the Notebook: Open 'VAE_with_MNIST.ipynb' in Jupyter Notebook or Google Colab and execute the cells sequentially.
   
