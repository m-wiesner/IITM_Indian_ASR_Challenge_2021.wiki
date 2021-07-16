|ID|  Description | En (WER) | Hin (WER) | Tam (WER) 
|--|--------------|-------|--------|--------
|0| HMM-GMM (train_${language}_final only) | 42.7 | | 
|1| CNN-TDNN-F (need to fix LM) |  - | 14.1 | 3.9 
|2| CNN-TDNN-F (fixed LM) |  - | 14.1 | 22.0 

(0) /expscratch/mwiesner/IITM_english_hybrid/exp/tri3_English/decode_dev_English_jhu_ho_spk
(2) /exp/aarora/kaldi4/egs/hte_asr/tamil_s5/archive/run_1/exp/chain_1a/cnn_tdnn_1a/decode_dev_Tamil_jhu_ho_spk \
(2) /exp/aarora/kaldi4/egs/hte_asr/hindi_s5/archive/run_1/exp/chain_1a/cnn_tdnn_1a/decode_dev_Hindi_jhu_ho_spk \