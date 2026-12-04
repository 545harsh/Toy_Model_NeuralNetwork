# Building a Neural Network from Scratch

A simple feedforward neural network implemented entirely using **Python and NumPy** to learn the XOR logical function. This project explores the fundamental concepts behind neural networks by implementing forward propagation, backpropagation, and gradient descent without using deep learning frameworks.

## Project Overview

The XOR problem is a classic example of a non-linearly separable classification problem. A single-layer perceptron cannot solve it because no single straight decision boundary can separate its two classes.

This project demonstrates how a neural network with a hidden layer can learn this non-linear relationship.

## Network Architecture

The network uses a fully connected architecture:

| Layer | Neurons | Activation |
|---|---:|---|
| Input | 2 | None |
| Hidden | 4 | Sigmoid |
| Output | 1 | Sigmoid |

**Architecture:** 2 → 4 → 1

## XOR Dataset

| Input A | Input B | Expected Output |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

## Concepts Implemented

- Artificial neurons, weights and biases
- Sigmoid activation function
- Forward propagation
- Mean Squared Error (MSE)
- Backpropagation using the chain rule
- Gradient descent
- Weight and bias optimization
- Decision boundary visualization

## Mathematical Foundations

### 1. Sigmoid Activation

\[
\sigma(x)=\frac{1}{1+e^{-x}}
\]

### 2. Forward Propagation

Hidden layer:

\[
Z_1=XW_1+b_1
\]

\[
A_1=\sigma(Z_1)
\]

Output layer:

\[
Z_2=A_1W_2+b_2
\]

\[
\hat{Y}=\sigma(Z_2)
\]

### 3. Loss Function

Mean Squared Error:

\[
L=\frac{1}{2m}\sum_{i=1}^{m}(\hat{y}_i-y_i)^2
\]

### 4. Gradient Descent

\[
W_{\text{new}}=W_{\text{old}}-\eta\frac{\partial L}{\partial W}
\]

## Project Structure

```text
toy-neural-network/
│
├── Toy_Neural_Network_From_Scratch.ipynb
├── xor_neural_network.npz
├── requirements.txt
└── README.md
```

## Technologies Used

- Python
- NumPy
- Matplotlib
- Google Colab

No PyTorch, TensorFlow, or other deep learning frameworks are used.

## How to Run

1. Clone this repository:

```bash
git clone https://github.com/YOUR_USERNAME/toy-neural-network.git
```

2. Navigate to the project directory:

```bash
cd toy-neural-network
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Open the notebook in Google Colab:

Upload `Toy_Neural_Network_From_Scratch.ipynb` to Google Colab and execute the cells sequentially.

## Results

The trained network is evaluated using all four XOR input combinations.

Expected classification:

| Input | Expected Output |
|---|---|
| [0, 0] | 0 |
| [0, 1] | 1 |
| [1, 0] | 1 |
| [1, 1] | 0 |

The project also generates:

- Training loss curve
- XOR decision boundary
- Prediction confidence visualization
- Final classification accuracy

## Learning Outcomes

Through this project, I explored:

1. How artificial neurons process numerical inputs.
2. How weights and biases influence predictions.
3. Why nonlinear activation functions are necessary.
4. How forward propagation generates predictions.
5. How backpropagation calculates gradients using the chain rule.
6. How gradient descent updates network parameters.
7. How a hidden layer enables learning non-linear relationships.

## Future Improvements

- Implement numerical gradient checking.
- Experiment with ReLU and tanh activation functions.
- Compare different hidden-layer sizes.
- Experiment with different learning rates.
- Implement additional toy classification problems.
- Reimplement the network using PyTorch and compare results.

## License

This project is available under the MIT License.

---

**Built as a learning project to understand neural networks from first principles.**