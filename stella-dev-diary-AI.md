
1. Connectionism and Distributed Representation Approach:
   Connectionism uses artificial neural networks to simulate brain-like information flow.
   Distributed representation encodes knowledge across many neurons.
   In MNIST, these approaches help recognize patterns like circles in digits.

2. Recent Progress in Deep Learning:
   Factors include abundant data, powerful hardware, and architectural innovations.
   Transfer learning and regularization techniques also contribute.
   Collaboration within the research community drives deep learning advancements.

3. Neurons in the Human Brain vs. AI Supercomputers:
   Human brains have ~86 billion neurons.
   Largest AI supercomputer (Hala Point) has 1.15 billion artificial neurons.
   In 2024, DeepSouth aims to simulate human brain-scale networks.

Certainly! Let's address each of your questions concisely:

1. Numpy Array Shape:
   The given Numpy array has dimensions 3x4 (3 rows and 4 columns).
   Therefore, its shape is represented as a tuple: (3, 4).

2. Neural Network Weights and Biases Shape:
   Assuming the neural network `net` has layers `[7, 13, 2]`, the shape of `self.weights` and `self.biases` in the constructor of `Network` would be:
     `self.weights`: A list of weight matrices with shapes [(13, 7), (2, 13)].
     `self.biases`: A list of bias vectors with shapes [(13,), (2,)].
3. Before training, a neural network’s initial weights and biases are randomly initialized. These initial parameters result in uninformed predictions. The network essentially “guesses” the output based on these random weights, leading to nonsensical or “trash” predictions. As training progresses, the network adjusts its parameters using backpropagation and gradient descent, gradually improving its predictions to match the correct labels. So, initially, the network’s output is far from reality due to its lack of knowledge about the data distribution and the task at hand.

4. Ordering Cost Function Outputs:
   The correct order of cost function outputs (from least to most) is:
     1. Underfitting
     2. Optimal Fit
     3. Overfitting

5. Effect of Learning Rate (η) in SGD:
     Large Learning Rate (η):
     May lead to unstable training or getting stuck.
     Weight updates may oscillate wildly.
     Small Learning Rate (η):
     Slow convergence or failure to train.
     May get stuck in local minima.
   Choosing an appropriate learning rate is crucial for effective training.

6. Stochastic Gradient Descent (SGD):
   The term "stochastic" refers to using random samples (mini-batches) from the training data for weight updates.
   Unlike normal gradient descent (which uses the entire dataset), SGD processes smaller subsets, making it faster and more adaptable.
   SGD can escape local minima and handle large datasets efficiently.

