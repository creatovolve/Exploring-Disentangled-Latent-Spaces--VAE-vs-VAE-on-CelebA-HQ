This repository presents a detailed comparative study of latent representation disentanglement in β-Variational Autoencoders (β-VAE) versus traditional VAEs, using the CelebA-HQ dataset.

The project investigates how scaling the KL-divergence term with a β-weight encourages the model to learn factorized and interpretable latent dimensions. Through extensive experiments, the study demonstrates how β-VAE isolates high-level semantic attributes—such as smile, gender, background texture, facial orientation, and illumination—more effectively than a standard VAE.

📌 Key Features

PyTorch implementation of VAE and β-VAE

Configurable β-values for systematic experimentation

Latent traversal visualizations

Reconstruction quality comparison

Latent Traversal in standard VAE
<img width="927" height="385" alt="Screenshot 2025-11-14 at 7 33 21 PM" src="https://github.com/user-attachments/assets/ea2dab20-8660-4cee-8d07-58b784555e8c" />

Latent Traversal in Beta-VAE
<img width="934" height="395" alt="Screenshot 2025-11-14 at 7 33 31 PM" src="https://github.com/user-attachments/assets/b49db5be-e2fb-45ff-be07-8e117723a8e2" />


