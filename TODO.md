Very rough TODO list.  Ask on IRC for more details.  #x264dev on freenode

* subme = 1 is broken (regression)
* fix segfault in mc_copy()  Samples available.
* Interlacing
* implement slice-max-mbs
* CQM input
* Use lookahead for variable f_code size in inter
* Denoise DCT coefficients
* enforce separate mpeg2 sane defaults?  1 second GOP and 2 B frames?
* automatically add --mpeg2 if the binary is named "x262"
* MV costs assume qpel
* improve B_SKIP detection (currently only used when the zero MV has no residual)


### ASM Tasks #
* fix level_run failures in checkasm  
* port ff_fdct_sse2 from libav to YASM  
* port ff_idct_xvid_sse2 from libav to YASM  
* quant_8x8_mpeg2  
* dequant_mpeg2_intra  
* dequant_mpeg2_inter  
* mc_luma_mpeg2  
* mc_chroma_mpeg2  
* get_ref_mpeg2  
* hpel_filter_mpeg2   
* zigzag_scan_8x8_field_mpeg2  
* x264_coeff_level_run64  
