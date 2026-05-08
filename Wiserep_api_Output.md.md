## WISeREP_API Output

If you choose to query WISeREP TransitionHunter will call the the WISeREP_API function: download_target_spectra()
(WISeREP_API: https://github.com/temuller/wiserep_api)

For a given SN name (i.e 2025vzq), spectra will be downloaded (as .fits and/or .ascii)
into a /spectra/SNname/ subfolder structure in the working directory along with a downloaded_spectra_info.csv file 
containing spectrum information such as IAU name, Date of Observation etc.

## raw/
All files downloaded through WISeREP_API, along with any spectra provided by the user before the query, will be copied into a raw/ directory. We recommend the user inspect raw/downloaded_spectra_info.csv for additional information on the observations and  any information (redshift) etc. reported, to inform future runs. 

## spectra/
After the files are copied, the spectra/ directory will be primed for SNID-SAGE batch analysis, removing duplicate files (keeping .fits preferentially when available).  