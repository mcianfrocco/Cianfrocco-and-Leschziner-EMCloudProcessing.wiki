Place the micrographs from the EMPIAR database into the _Micrographs_ folder within _Relion_refinement_ that you downloaded and unzipped from Data Dryad.

`$ cp *.mrcs Relion_refinement/Micrographs`

Rename the micrographs to have .mrc as the extension: 

<pre>$ foreach file (*.mrcs)
mv $file ${file:r}
end</pre>

Run the following relion extraction command (this needs to be run from the folder above _Micrographs/_) using the existing .box and ctffind log files: 

<pre>$ /programs/x/relion/1.3/bin/mpirun -np 22 relion_preprocess_mpi --o particles --mic_star all_micrographs_ctf.star --coord_suffix .box --extract --extract_size 240 --norm --bg_radius 98 --white_dust 5 --black_dust 5 --invert_contrast </pre>

