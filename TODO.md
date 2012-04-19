Very rough TODO list.  Ask on IRC for more details.  #x264dev on freenode

* 4:2:2 is broken for subme > 5
* interlacing (bounty available $$$)
* slice-max-mbs
* use lookahead for variable f_code size in inter
* denoise DCT coefficients
* enforce separate mpeg2 sane defaults?  1 second GOP and 2 B frames?
* merge hpel_mpeg2 with get_ref/mc_luma
* merge mc_luma and mc_chroma?
* MV costs assume qpel
* improve B_SKIP detection (currently only used when the zero MV has no residual)
* trellis

### ASM Tasks #
* sub8x8_dct_mpeg2 (port the inline version from lavc to YASM)
* add8x8_idct_mpeg2 (port the inline version from lavc to YASM)
* x264_coeff_level_run64
* hpel_filter_mpeg2
* dequant_mpeg2_inter
* mc_chroma_mpeg2  
* get_ref_mpeg2  
* dequant_mpeg2_intra  
* mc_luma_mpeg2  
* zigzag_scan_8x8_field_mpeg2  

ASM functions are sorted with the most expensive first.