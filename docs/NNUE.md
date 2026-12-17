# What is a NNUE?

An efficiently updatable neural network is a neural network architecture that takes advantatge of having minimal changes in the networks inputs between subsequent evaluations.

## Why are we using a NNUE?
In chess and similar games, input game states, change by one movement at a time. This fulfills one of the three principles of NNUE:

1. The network should have a relatively low amount of non-zero inputs. [1]
2. Inputs change as little as possible between subsequent evaluations. JACKPOT
3. The network should be simple enough to facillitate low-precision inference in interger domain. MORE ON THIS LATER ALSO, THIS IS ONLY ABOUT PERFORMANCE[LATER_CHECK] 


[1] - When network scaled in size, the inputs must become sparse. Sparsity as having few non-zero components or having few components not close to zero. Small amount of non-zero inputs places a low upper bound on the time required to evaluate the network in cases where it has to be evaluated in its entirety. This is the primary reason why NNUE networks can be large while still being very fast to evaluate.

## Layers in NNUE

NNUE relies on simple layers. 

- Linear. Basic matrix multiplication of weights.
- ReLU activation function.

Usually 2-4 layers, pretty shallow. Most knowledge is kept by 1st layer.

### Linear layer 

y = Wx + b, where y is output (prediction), W weight matrix of size (out_features, in_features), x input column of size in_features, b bias column vector of size (out_features)

### Linear layer with sparse inputs

if(x[i] != 0), take column i of W, multiply it by x[i] and add to result. 

We can ignore thousands of columns of W simply because of this, making it more efficient.

### Clipped ReLU layer

ReLU = max(0, n)
Clipped ReLU is also bounded by above: min(max(x, 0), 1)
This adds non-linearity to NN. ReLU is better, but Clipped ReLU performs way faster.

### Sigmoid

$$y = \frac{1}{1 + e^{-kx}}$$

k is a parameter that determines how stretched the shape is.

#### Differences with Clipped ReLU

1. Sigmoid is smooth. It is differentiable everywhere. The gradient never dissapears.
2. Sigmoid is non-linear, output saturates towards [0, 1] but never reaches it.

Sigmoid is better for learning than ReLU, but it is costly and unsuitable for evaluation in integer domain.[LATER_CHECK] 

### Consider coming back to Quantmoid4, approximation of sigmoid for 8-bit

### Pooling layers[LATER_CHECK] 

Pooling layers reduce dimensionality.

[LATER_CHECK] Apply a function **F** over non-overlapping spans of the input, where **F** has more inputs than outputs

Types of pooling layers:

1. Average Pooling: output average of inputs. Good for any number of inputs.
2. Max Pooling: output maximum of inputs. good for any number of inputs
3. Product pooling: output product of inputs. Stockfish.ONLY WORKS WELL WITH 2 INPUTS
[LATER_CHECK] 

## Simple input feature set

Board has 64 squares. 6 piece types. 2 colors.

64*6*2 = 768 possible tuples

If there is a piece P of color C on square S we set input (S, P, C) to 1. Zero otherwise.

We can at most say were there are the 32 pieces of the board. 768 possible inputs, only 32 are non-zero every single time, and only 1 changes usually (exceptions with taking pieces and castling, which can change 4 inputs.)

tuple <square, piece, color> 

## Simple NNUE network

- Input Layer: 768 inputs. 64 squares * 6 types of piece * 2 colors.
- Hidden Layer 1: 8 nodes
- Hidden Layer 2: 8 nodes
- Output Layer: 1 node

What is within each node? A numerical representation of a HalfKP tuple.

**Accumulator**: the columns of the Weights matrix that we add and remove after moving a piece (inputing different X, but almost identical with only the difference from movement).

Example: move pawn from e2 to e4
- Subtract column of W that represented that state
- Add column of W that represents new state

Best implemented that accumulator is not updated when undoing a move.

#### HalfKP

(our_king_square, piece_square, piece_type, piece_color)

piece_type is NOT a king.

For each king position, there is a set of features P: (piece_square, piece_type, piece_color)

Net will understand better relation of pieces to king.

Total number of features: 64 possible king pos * 64 possible !king piece pos * 5 piece types * 2 colors = 40960 input nodes at Input Layer. A fraction of them will activate. Sparse.

p_idx = piece_type * 2 + piece_color
halfkp_idx = piece_square +(p_idx + king_square * 10) * 64

When king moves, accumulator refreshes because all pieces are tied to it.

## Accumulators

Each color has an independent accumulator.

A_w = Accumulator for white
A_b = Accumulator for black

Concatenate A_w and A_b placing in front the player that has to move. NNUE will learn tempo!

[LATER_CHECK] Consider concatenating interleave later. A_w[0], A_b[0], A_w[1], A_b[1], ... , A_w[n], A_b[n]

### Which set of weights to use for each perspective?

Two options:

1. Same weights for both perspectives. Board state needs to be oriented. Mirror position, swap color of piece's. Shogi used rotational symmetry. Stockfish tried it and worked pretty well. Probably dismiss and go with mirroring.

2. Different weights for different perspectives. Larger size and longer training time but it might be better. Simpler implementation, no rotation/mirroring.

[LATER_CHECK]  Consider later which to use.
