Using the Relion GUI, select the final 'unfil' volumes and perform postprocess: 

<pre>relion_postprocess --i Refine3D/run1_ct22_ct27 --o Refine3D/run1_ct22_ct27_half2_class001_unfil_postprocess --angpix 1.77 --auto_mask --inimask_threshold 0.0474 --extend_inimask 5 --width_mask_edge 4 --mtf falcon_mtf_300kv.star --auto_bfac --autob_lowres 10 </pre> 

My resulting maps can be found: 

`Refine3D/run1_ct22_ct27_half2_class001_unfil_postprocess*`