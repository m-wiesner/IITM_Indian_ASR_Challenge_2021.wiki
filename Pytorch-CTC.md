|ID|  Description | En (WER) | Hin (WER) | Tam (WER) 
|--|--------------|-------|--------|--------
|1| Pytorch-CTC Conformer Baseline Greedy Decoding |  27.5 | |  
|1a|  &nbsp; + 6gram sentence-piece LM | 25.7 | | 
|1b|  &nbsp; &nbsp;  + Blank and repeat penalty 7.0 | 24.9 | 18.6 | 38.1
|1c|  &nbsp; &nbsp; &nbsp; + training vocabulary | 24.0 | 17.6 | 43.8
|1d|  &nbsp; &nbsp; &nbsp; &nbsp; + oov recovery | 23.8 | 17.5 | 39.3

(1) /expscratch/mwiesner/IITM_{english,hindi,tamil}/exp/conformer_specaug_16x4x256_dec1-gpus_8-lr_0.002-lrs_onecycle_bs_128-e_60-wd_0.0-vocab_1000-fs_1-sub_1-opt-adam/score_ctclat/dev_English_jhu_ho_spk/acwt_2.3_7.0_words_5000/scoring_kaldi/penalty_0.0/wer_5