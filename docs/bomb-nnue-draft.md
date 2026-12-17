
# Summary of a generalized NNUE

## Layers

- Input layer: (num_squares_board) x (types_of_pieces) x (num_colors) = Biggest layer, learns most information
  
- Hidden layers: way smaller: (8-16-32 nodes), 1-2-3 layers max?

- Output layer: 1 node, what does output exactly?

- Study Pooling layers. Product pooling is used by stockfish.

## Activation functions

Sigmoid, ReLU and Clipped ReLU. From learns most and more costly, to learns least and cheapest. Sigmoid's gradient never disappears (smooth).

## Input data

If there is a piece P of color C on square S we set input (S, P, C) to 1. Zero otherwise.

num_p x num_c x num_s = size of input layer

example: chess

6 x 2 x 64 = 784 nodes

HalfKP is intersting but in our game there's no king. We'll consider other types of input.

Low number of input nodes will affect sparsity?

Are there smarter ways to input board state?

## Accumulators [double check]

The columns of W matrix that we add and remove after moving a piece (inputing different X, but almost identical with only the difference from movement).

Example: move pawn from e2 to e4
- Subtract column of W that represented that state
- Add column of W that represents new state

Best implemented that accumulator is not updated when undoing a move.
