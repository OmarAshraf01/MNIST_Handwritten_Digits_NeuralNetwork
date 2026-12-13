# MNIST handwritten digits

Two PyTorch models on MNIST, written for the intro to deep learning project in Udacity's AI Programming with Python nanodegree.

I built the first one to see the baseline and the second to see how much a convolutional network adds on the same data.

## The two models

**Linear baseline.** 784 inputs, two hidden layers of 512 and 256, 10 outputs, ReLU, cross entropy, plain SGD with momentum 0.9 for 10 epochs. Test accuracy 97.95%.

**Improved network.** Two convolutional layers (32 then 64 filters, 3x3, max pooling after each), dropout 0.25, then 128 hidden units and 10 outputs. Adam, 20 epochs. Test accuracy 99.05%.

Both numbers are the ones printed in the notebook on the 10,000 test images.

## What is in here

- `MNIST_Handwritten_Digits.ipynb` - the notebook, both models, the training loops and the accuracy checks
- `MNIST_Handwritten_Digits.html` - the same notebook exported to HTML with its outputs
- `improved_mnist_net.pth` - saved weights of the improved model
- `training_loss.png`, `training_loss_improved.png` - loss curves
- `data/` - the MNIST files, downloaded by torchvision

## Running it

```
pip install -r requirements.txt
jupyter notebook MNIST_Handwritten_Digits.ipynb
```

Run the cells in order. The dataset downloads itself through `torchvision.datasets.MNIST` into `data/`. A GPU helps but the notebook runs on CPU.

## Note

The exercise material is Udacity's, the model definitions and training loops are mine. No license is asserted over the course content.
