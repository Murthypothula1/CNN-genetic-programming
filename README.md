# Convolutional Neural Network Design Via Genetic Programming

## About the Project

This project explores how evolutionary techniques can be used to automatically design **Convolutional Neural Network (CNN) architectures** for image classification.

Instead of designing the CNN architecture completely by hand, the project uses a simplified **genetic/evolutionary search approach** to generate and improve different CNN architectures.

## Dataset

The project uses the **Fashion-MNIST** dataset, which contains 28×28 grayscale images from 10 clothing categories.

A manageable subset of the dataset is used for experimentation so that the evolutionary search can be performed within available computational resources.

## How We Are Doing It

The project follows these main steps:

1. Load and preprocess the Fashion-MNIST dataset.
2. Build a manually designed **baseline CNN**.
3. Generate different CNN architecture configurations.
4. Train and evaluate each architecture using validation accuracy.
5. Calculate a fitness score based on **validation accuracy and model complexity**.
6. Select the better-performing architectures.
7. Apply **crossover and mutation** to create new architectures.
8. Repeat the process for several generations.
9. Select the best evolved CNN architecture.
10. Retrain and test the best architecture.
11. Compare the evolved CNN with the baseline CNN.

## Method

The project uses a simplified evolutionary architecture-search method involving:

- Population generation
- Fitness evaluation
- Selection
- Crossover
- Mutation
- Generation-based evolution

The CNN architectures can vary in aspects such as the number of convolutional layers, number of filters, dense-layer size, and dropout.

## Goal

The main goal is to investigate whether evolutionary search can automatically find a CNN architecture that provides **competitive image-classification performance while controlling model complexity**.

## Technologies

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Fashion-MNIST
- Google Colab

## Future Improvements

The search can be improved by:

- Increasing the population size
- Increasing the number of generations
- Expanding the CNN architecture search space
- Using a larger dataset
- Running the experiment with different random seeds
- Comparing more evolved architectures

This will provide a stronger evaluation of the evolutionary CNN design approach.
