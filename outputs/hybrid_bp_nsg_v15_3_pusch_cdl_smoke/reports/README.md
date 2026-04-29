# Hybrid BP-NSG GRAND v15 Evaluation

| profile | snr_db | decoder | fer | ber_internal | payload_ber | avg_latency_ms | avg_queries | p95_queries | rescue_rate | crc_fail_rate | avg_crc_valid_candidates | avg_parity_valid_candidates | pattern_test_engine | early_accept_crc_valid |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| AWGN | 1 | hybrid_bp_nsg | 0.625 | 0.132331 | 0.144653 | 862.296 | 4066.38 | 6508 | 0.3125 | 0.625 | 0.375 | 3.90625 | packed | True |
| AWGN | 1 | bp_nms_20 | 0.9375 | 0.132384 | 0.150635 | 163.599 | 0 | 0 | 0 | 0.9375 | 0 | 0 | packed | True |
| AWGN | 1 | bp_nms_50 | 0.8125 | 0.123502 | 0.140747 | 377.825 | 0 | 0 | 0 | 0.8125 | 0 | 0 | packed | True |
| AWGN | 3 | hybrid_bp_nsg | 0 | 0 | 0 | 62.2697 | 0.001 | 0 | 0.001 | 0 | 1 | 1 | packed | True |
| AWGN | 3 | bp_nms_20 | 0.001 | 7.36301e-05 | 9.76563e-05 | 61.6128 | 0 | 0 | 0 | 0.001 | 0 | 0 | packed | True |
| AWGN | 3 | bp_nms_50 | 0 | 0 | 0 | 61.6346 | 0 | 0 | 0 | 0 | 0 | 0 | packed | True |
| CDL_C | 8 | hybrid_bp_nsg | 0.5 | 0.216738 | 0.217871 | 530.113 | 3252.93 | 6507.05 | 0.05 | 0.5 | 0.5 | 3.375 | packed | True |
| CDL_C | 8 | bp_nms_20 | 0.55 | 0.250128 | 0.245215 | 101.467 | 0 | 0 | 0 | 0.55 | 0 | 0 | packed | True |
| CDL_C | 8 | bp_nms_50 | 0.525 | 0.250128 | 0.247266 | 233.775 | 0 | 0 | 0 | 0.525 | 0 | 0 | packed | True |
| CDL_C | 12 | hybrid_bp_nsg | 0.540541 | 0.222834 | 0.230574 | 529.614 | 3516.43 | 6507.2 | 0 | 0.540541 | 0.459459 | 3.37838 | packed | True |
| CDL_C | 12 | bp_nms_20 | 0.540541 | 0.25958 | 0.260769 | 97.2947 | 0 | 0 | 0 | 0.540541 | 0 | 0 | packed | True |
| CDL_C | 12 | bp_nms_50 | 0.540541 | 0.260922 | 0.261085 | 229.95 | 0 | 0 | 0 | 0.540541 | 0 | 0 | packed | True |
