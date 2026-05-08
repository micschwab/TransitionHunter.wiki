## SNID-SAGE OUTPUT

For our purposes, we are running SNID-SAGE using a batch-processing command and maximal output. This is relatively time-consuming and returns a lot of output, but it provides the user with all of the diagnostic plots produced during SNID-SAGE analysis and machine-readable pre-processed spectra and templates for ease of plotting and comparison for interesting cases.

## snid_results/

The results of this analysis are stored by TransitionHunter in a **snid_results/** folder, where you can find individual reports for each epoch saved in a folder corresponding to the filename, as well as the machine-readable batch results table (batch_results.csv) that TransitionHunter reads in for its analysis. 

### batch_analysis_report.txt
There is also an LLM-powered summary providing even more details saved as a txt file named batch_analysis_report.txt. We encourage the user to check the best-fit template matches saved as .png files within this hierarchy for spectra that have been confidently classified, as determined by TransitionHunter.  

## Output structure

| Per spectrum | Summary |
|---|---|
| `.output`, `.fluxed`, `.flattened`,  |`batch_analysis_report.txt` and `batch_results.csv` |

By our specifications, additional plots are generated per spectrum such as `{name}_flux_spectrum.png`, `{name}_flattened_spectrum.png`, `{name}_3d_gmm_clustering.png`, `{name}_redshift_age.png`, and `{name}_cluster_subtypes.png`.
