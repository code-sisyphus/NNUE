DISCLAIMER: This study index was built with AI. Im using it to double check that im truly understanding the concepts behind the stockfish NNUE. I'm not actively coding or building anything with AI. 

I've looked up videos, blogs, but tbh there isn't much quality documentation on the NNUE for learning it comfortably. I'm using the official Stockfish documentation as much as I can.

At another occasion I will make clean notes on this so I can help other people that want to learn this NNUE just as I am.

# Stockfish NNUE — Mastery Roadmap

Goal: Understand how Stockfish's NNUE works from mathematical foundations to actual C++ implementation.

## 1. Input Features and Weight Matrix
- [x] Understand input features.
- [x] Understand binary feature activation (0 or 1).
- [x] Understand weight matrix dimensions.
- [x] Understand rows (features) and columns (neurons).
- [x] Understand why inactive features can be ignored.

## 2. Accumulator
- [x] Understand what an accumulator is.
- [x] Understand bias initialization.
- [x] Understand summing active feature weight vectors.
- [x] Calculate an accumulator manually.
- [x] Understand A = b + xW.
- [x] Understand mathematical multiplication vs. optimized implementation.

## 3. Incremental Accumulator Updates
- [x] Understand removed and added features.
- [x] Calculate incremental updates manually.
- [x] Understand why unchanged features don't need recalculation.
- [x] Understand why bias isn't added again.
- [x] Understand why updating is cheaper than recomputing.

## 4. Activation Functions
- [x] Understand Clipped ReLU.
- [x] Apply Clipped ReLU manually.
- [x] Understand pre-activation accumulator values.
- [x] Understand why activated outputs cannot be incrementally updated using raw weights.
- [x] Understand information loss caused by clipping.

## 5. HalfKP and Perspectives
- [x] Understand king-relative features conceptually.
- [x] Understand why moving a piece changes feature indices.
- [x] Understand why moving a king can invalidate an entire perspective's feature representation.
- [x] Understand White and Black perspectives.
- [x] Understand incremental updates after ordinary piece moves.
- [x] Understand why a king move generally requires a refresh for its own perspective.

## 6. Accumulator Caching
- [x] Understand accumulator reuse.
- [x] Understand backtracking in the search tree.
- [x] Understand identical feature representations across different move histories.
- [ ] Study Stockfish's actual accumulator cache implementation.
- [ ] Understand Finny tables.
- [ ] Understand cache indexing and cache misses.
- [ ] Understand how accumulator states are stored and reused.

## 7. Quantization and Integer Arithmetic — NEXT SESSION
- [ ] Understand quantization.
- [ ] Convert floating-point weights into integer weights.
- [ ] Understand scaling factors.
- [ ] Calculate quantized accumulator values.
- [ ] Understand rounding and quantization error.
- [ ] Understand integer overflow and accumulator ranges.
- [ ] Understand why Stockfish uses integer arithmetic.
- [ ] Understand how quantization affects Clipped ReLU.
- [ ] Understand scaling between neural network layers.
- [ ] Understand shifts and rescaling in integer arithmetic.

Resume examination at: Level 8 — Quantization, Question 1.

## 8. Neural Network Architecture
- [ ] Understand the complete NNUE forward pass.
- [ ] Understand subsequent hidden layers.
- [ ] Understand activation functions between layers.
- [ ] Understand output layers and evaluation scores.
- [ ] Understand how both perspectives are combined.
- [ ] Understand the relationship between NNUE output and chess evaluation.

## 9. Performance Optimizations
- [ ] Understand SIMD.
- [ ] Understand vectorized integer operations.
- [ ] Understand memory alignment.
- [ ] Understand cache locality.
- [ ] Understand why data layout matters.
- [ ] Understand incremental evaluation performance.

## 10. Actual Stockfish Source Code
- [ ] Locate NNUE architecture definitions.
- [ ] Read feature transformer implementation.
- [ ] Read accumulator refresh logic.
- [ ] Read incremental accumulator update logic.
- [ ] Read accumulator caching implementation.
- [ ] Trace a real chess move through the NNUE evaluation pipeline.
- [ ] Understand the complete evaluation process.

## Mastery Criteria

A section is mastered only when I can:

1. Explain it without notes.
2. Derive its mathematics independently.
3. Solve numerical exercises.
4. Explain why the implementation is designed that way.
5. Connect the concept to actual Stockfish C++ code.
