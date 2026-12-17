# NNUE

An efficiently updatable neural network (NNUE) was made to replace the evaluation of Shogi, chess and other board games using alpha-beta searchers running on a CPU.

Invented in 2018 and first used in shogi.

## Architecture

Four Weight layers: W1(16 bit intergers) and W2, W3 and W4 (8-bit). 
Four fully connected layers, ReLU activation functions and outputs a single number, the score of the board.

For starters, it uses a massive, sparse input layer, HalfKP feature set. 
Since one piece moves at a time, engine does not need to compute inference again from scratch, it can update only the changed neurons from said move.

First layer is linear, without activation function, allowing for this addition/subtraction after each move possible.

First layer is huge but fast because it is sparse




[DISCLAIMER]
ALL THIS IS USEFUL, BUT I REALLY WANT TO COMPREHEND IT TO BUILD IT FROM SCRATCH ON PYTHON.

The problem or, what makes this interesting, is that im going to use this NNUE, train it from scratch and bring its weights to a Java Inference library. 

Why? Because this project is built with Java as programming language.

Bringing inference to python from Java and the results back would be too costly.

That's why we'll bring the pretrained net to Java and execute inference within!

For privacy purposes I won't explain exactly how my uni's project is, but the NNUE im building here will be extremly similar to the one for the uni assignment!

Hi!