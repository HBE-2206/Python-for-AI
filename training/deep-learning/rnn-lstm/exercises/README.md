# RNN & LSTM — Exercises

Use the [sequence modeling notebook](../notebooks/rnn_lstm_starter_lab.ipynb).

## Concept checks
1. Explain the dimensions of an input with shape (batch, time, features).
2. What information is represented by hidden state and cell state?
3. Why can gradients vanish or explode in recurrent networks?
4. Describe the roles of LSTM input, forget and output gates.
5. Compare sequence-to-one and sequence-to-sequence tasks.
6. Why must time-series evaluation preserve chronological order?
7. What problems can padding introduce, and how can masking/packing help?

## Practical tasks
1. Change sequence length and hidden size; inspect output, hidden and cell shapes.
2. Reverse a sequence and compare model outputs.
3. Compare a vanilla RNN and an LSTM on the same synthetic task.
4. Implement a persistence baseline for a forecasting dataset.
5. Compare MAE and RMSE; explain their sensitivity to large errors.
6. For text classification, compare a majority baseline with an LSTM and report macro-F1.

## Submission
- [ ] Explain the data split and leakage controls.
- [ ] Record tensor shapes and model settings.
- [ ] Include baseline comparison and task-appropriate metrics.
- [ ] Discuss at least one failure case.
