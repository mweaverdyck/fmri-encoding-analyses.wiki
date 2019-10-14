Project variables and functions are sourced from funcs For outline of analysis steps, type:<br>
`source funcs`<br>
`get_outline`

Note that most scripts will take in subjects in either the full sub-id format (sub-123) or as the number (123). To run all subjects use 'all'. To run new subjects that have not been run at this stage, use 'new'. Below, if 'sub-id' is used, either sub-123 or 123 are accepted. If 'sub-num', only 123 is accepted. if 'sub', any format/term is available. You can always run multiple subjects

Pre-analysis, behavioral files (*events.tsv) must be in each subject's func/ directory. Currently, this is done by [mounting](https://www.ccn.ucla.edu/wiki/index.php/Hoffman2:Sharing_Filesystems) the directory on Hoffman2 to the local computer where these files are saved. To copy the behavioral files, run <br>
`bash copy_behav <sub-id>`

1. Copy the dicom files from the dicom server to the project directory<br>
`bash copy_dcm <sub-id>`

2. Convert neuro data to BIDS using custom script<br>
`python organize_as_BIDS.py <sub-num>` 

4. Run full first-level analysis<br>
`bash run_script full <sub>`
    1. Run reconall to reconstruct anatomicals in freesurfer<br>
        `bash run_script reconall <sub>`

    1. Use fmriprep to preprocess data<br>
        `bash run_script fmriprep_norecon <sub>`

    1. Run GLM in nistats to get one contrast per node per task<br>
        `bash run_script glm <sub>`

    1. Run RSA on each task and create difference images<br>
        `bash run_script rsacorr <sub>`

5. Run Quality Assurance tests<br>
`R qa_motion.R`

6. Run second-level statistical testing<br>
`Rscript --vanilla --verbose level2_ttest_parc.R`