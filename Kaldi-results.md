|ID|  Description | En (WER) | Hin (WER) | Tam (WER) 
|--|--------------|-------|--------|--------
|0| HMM-GMM (train_${language}_final only) | 42.7 | | 
|1| CNN-TDNN-F (need to fix LM) |  - | 14.1 | 3.9 
|2| CNN-TDNN-F (fixed LM) |  - | 14.1 | 22.0 
|3| CNN-TDNN-F (with fixed splits)  |  16.2 | 13.1 | 21.0
|3| + 5 gram (LM with only "long" utterances) |  16.4 | 13.6 | 22.1
|3| + rnnlm |  15.1 | 11.9 | 21.2
|3| (decoding challenge devset) 3 gram |  7.1 | 6.1 | 7.5
|3| 5 gram |  6.6 | 5.7 | 7.6
|3| eval 5-gram (best) |  6.4 (4.8) | 5.9 (3.5)| 6.1 (5.2)
|3| 5 gram (LM with all training "long" utterances) | 5.0 | 3.2 | 5.6
|3| eval 5 gram  (LM with all training "long" utterances)(best)|  4.85(4.51) | 3.32(3.35)| 5.20(5.13)
|3| rnnlm (LM with all training "long" utterances) | 4.8 |  3.0 | 5.6
|3| eval rnnlm (LM with all training "long" utterances)|  4.83 |3.12 | 
|3| 5 gram (LM with prompt disjoint "long" utterances) |  6.9 | 5.4 | 7.8
|3| rnnlm | 7.9| 6.4 | 7.8

(0) /expscratch/mwiesner/IITM_english_hybrid/exp/tri3_English/decode_dev_English_jhu_ho_spk \
(2) /exp/aarora/kaldi4/egs/hte_asr/tamil_s5/archive/run_1/exp/chain_1a/cnn_tdnn_1a/decode_dev_Tamil_jhu_ho_spk \
(2) /exp/aarora/kaldi4/egs/hte_asr/hindi_s5/archive/run_1/exp/chain_1a/cnn_tdnn_1a/decode_dev_Hindi_jhu_ho_spk \
(3) /exp/aarora/kaldi4/egs/hte_asr/s5/exp/chain_1a/cnn_tdnn_1a/decode_dev_English_jhu_ho_spk \
(3) /exp/aarora/kaldi4/egs/hte_asr/hindi_s5/exp/chain_1a/cnn_tdnn_1a/decode_dev_Hindi_jhu_ho_spk \
(3) /exp/aarora/kaldi4/egs/hte_asr/tamil_s5/exp/chain_1a/cnn_tdnn_1a/decode_dev_Tamil_jhu_ho_spk \