Very rough TODO list.  Ask on IRC for more details.  #x264dev on freenode

* subme 1 is broken (regression)
* 4:2:2 is broken for subme > 5
* fix segfault in mc_copy()  (samples available)
* interlacing
* slice-max-mbs
* use lookahead for variable f_code size in inter
* denoise DCT coefficients
* enforce separate mpeg2 sane defaults?  1 second GOP and 2 B frames?
* have the build system create an "x262(.exe)" binary (copy or soft/hard link TBD)
* MV costs assume qpel
* improve B_SKIP detection (currently only used when the zero MV has no residual)


### ASM Tasks #
* sub8x8_dct_mpeg2
* add8x8_idct_mpeg2
* x264_coeff_level_run64
* x264_coeff_level_run63
* hpel_filter_mpeg2
* dequant_mpeg2_inter
* mc_chroma_mpeg2  
* get_ref_mpeg2  
* dequant_mpeg2_intra  
* mc_luma_mpeg2  
* zigzag_scan_8x8_field_mpeg2  

ASM functions are sorted with the most expensive first.