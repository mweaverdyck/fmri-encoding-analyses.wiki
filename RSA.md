# rsa_corr.py

This script runs RSA on each task in python. This can be performed within a parcellation or in a searchlight procedure (note, searchlight still contains bugs).

1. Model representational dissimilarities matrices (RDMs) are created for degree and geodesic distance.
1. Within each ROI (parcel in parcellation, sphere in searchlight), the neural RDM is calculated using correlation distance for each task (*friend* and *number*).
1. Each tasks' neural RDM is independently correlated with each model RDM using Spearman correlation.
1. The resulting correlation coefficient is saved to a single csv file for that subject, as well as a nifti, resulting in four output images:
    1. Task = Friend
        1. Correlations with distance RDM
        1. Correlations with degree RDM
    1. Task = Number
        1. Correlations with distance RDM
        1. Correlations with degree RDM
1. Once the entire brain has been analyzed using the above steps, two difference images are generated:
    1. Distance correlations: friend task minus number task
    1. Degree correlations: number task minus friend task