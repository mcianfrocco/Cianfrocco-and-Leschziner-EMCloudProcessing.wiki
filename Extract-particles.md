Place the micrographs from the EMPIAR database into the _Micrographs_ folder within _Relion_refinement_ that you downloaded and unzipped from Data Dryad.

`$ cp *.mrcs Relion_refinement/Micrographs`

Rename the micrographs to have .mrc as the extension: 

<pre>$ foreach file (*.mrcs)
mv $file ${file:r}
end</pre>

Run relion extraction command from _extract_particles_nobin.run_ (change the number of processors to the number of CPUs on your machine). This needs to be run from the folder above _Micrographs/_: 

<pre> $/programs/x/relion/1.3/bin/mpirun -np 22 relion_preprocess_mpi --o particles_noBin_noEdge 
--mic_star all_micrographs_ctf.star --coord_suffix .box --extract --extract_size 240 --norm 
--bg_radius 98 --white_dust 5 --black_dust 5 --invert_contrast </pre>