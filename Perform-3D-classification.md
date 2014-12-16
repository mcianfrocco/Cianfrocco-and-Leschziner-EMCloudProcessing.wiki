After you upload the extracted particle stacks and files downloaded from Data Dryad to an Amazon EBS volume, boot up a cluster with the EBS volume mounted (read more about how to do that [here] (https://sites.google.com/site/emcloudprocessing/home/)). Essentially you need all files _except_ the micrographs.

Once on the cluster, submit the 3D classification job to the cluster using the script _run_3DClass_177pix.run_: 

<pre>#!/bin/bash

#$ -cwd
#$ -S /bin/bash
#$ -pe orte 320
#$ -q all.q
#$ -V
#$ -N run_3Dclass_177

mpirun relion_refine_mpi --o Class3D/run4 --i particles_noBin_noEdge_MagUpdate.star --particle_diameter 350 --angpix 1.77 --ref emd_2275_scaled_bin4_filt60A_sca_240.mrc --firstiter_cc --ctf --iter 25 --tau2_fudge 3 --K 3 --flatten_solvent --zero_mask --oversampling 1 --healpix_order 2 --offset_range 5 --offset_step 2 --sym C1 --norm --scale  --j 1 --memory_per_thread 4</pre>

After 8 - 15 iterations, you'll see that the resolution and 3D volumes converge. At this point, you will continue the refinement using local angular searches (within 10 degrees) and a smaller angular sampling (1.8 degrees). Submit job _run_3DClass_177pix_local.run_:

<pre>#!/bin/bash

#$ -cwd
#$ -S /bin/bash
#$ -pe orte 320
#$ -q all.q
#$ -V
#$ -N run_3Dclass_177_local

mpirun relion_refine_mpi --o Class3D/run4_local_ct8 --continue Class3D/run4_it008_optimiser.star --iter 20 --tau2_fudge 3 --oversampling 1 --healpix_order 4 --sigma_ang 3.33333 --offset_range 5 --offset_step 2 --j 1</pre>

Let this run until it finishes at 20 iterations.