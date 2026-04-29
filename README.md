# Hybrid BP + AI-Residual GRAND v15.3 balanced-training standalone

v15.3 is a standalone replacement package for the residual AI/Tanner-GRAND decoder.

Main v15.3 changes versus v15.2:
- fixes the v15.2 training-history metric collision where `val_weight_acc` was mixed with the weight-class loss;
- uses stratified profile/SNR dataset generation so CDL-C samples are intentionally kept instead of being mostly rejected by filtering;
- removes exact residual-weight classification from the main optimization loss (`weight: 0.0`) because the decoder does not use the exact class and it dominated validation loss;
- reduces reranker loss pressure and increases regularization for less overconfident training;
- keeps packed syndrome testing, early CRC accept, and resumable adaptive evaluation.

See `COMMAND_FLOW.md` for the exact run order.
