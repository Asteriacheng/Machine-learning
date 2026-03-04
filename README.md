# Machine-learning
Modelpath: 
https://colab.research.google.com/drive/1S6tg6XCl9EdsmSLF_u6RMRqYOu8w6w_T?usp=sharing

The training pipeline is designed to build a robust multilayer perceptron (MLP) classifier for the 
Kuzushiji-MNIST dataset. The dataset is first loaded and normalize, then split into training and 
validation subsets. The model adopts a deep MLP architecture with a flattening layer, two 
hidden layers incorporating Batch Normalization, ReLU activation, and Dropout regularization 
to reduce overfitting. Training is performed using mini-batch optimization with the AdamW 
optimizer and CrossEntropyLoss. The procedure follows an iterative epoch-based loop, 
including forward propagation, backpropagation, gradient clipping for numerical stability, and 
parameter updates. Finally, loss and accuracy plots from both the debugging and full training 
stages are presented to evaluate model performance.
