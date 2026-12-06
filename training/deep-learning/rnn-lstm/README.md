# RNN & LSTM — Sequence Modeling

**Author:** Hazem Elshafey | HBE_2206  
**Goal:** Understand recurrent state and gated sequence models for time-series or text tasks.  
**Status:** Notebook expanded and malformed starter syntax corrected; clean-runtime verification pending.

## Learning outcomes
- Represent sequences with batch, time and feature dimensions.
- Explain hidden state and sequence-to-one/sequence-to-sequence tasks.
- Describe vanishing and exploding gradients in recurrent networks.
- Explain LSTM input, forget and output gates and the cell state.
- Compare vanilla RNN, LSTM and GRU at a conceptual level.
- Handle padding, variable-length batches and chronological evaluation.

## Study sequence
1. Sequential data and temporal dependencies.
2. Vanilla RNN and hidden state.
3. Gradient flow and long-range dependency limitations.
4. LSTM cell and gates.
5. GRU overview.
6. Batching, padding, masking and packed sequences.
7. Forecasting/classification metrics and leakage prevention.

## Practical notebook
[RNN & LSTM lab](notebooks/rnn_lstm_starter_lab.ipynb) demonstrates tensor shapes, a sequence classifier and a synthetic optimization step. It is a mechanics demonstration, not a benchmark result.

## Project
Choose one: (A) time-series forecasting with a chronological split and persistence baseline, or (B) sentiment sequence classification with a documented text dataset and majority-class baseline. See [project brief](project/README.md).

## Completion
- [ ] Explain LSTM gates and tensor shapes.
- [ ] Run notebook top-to-bottom.
- [ ] Complete exercises.
- [ ] Complete one project track.
- [ ] Document leakage controls and limitations.
