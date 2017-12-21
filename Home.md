Welcome to the osirix-bids-output wiki!

## How to use (development version demo)

1. Select the required studies. Click Plugins -> Database -> BIDS Output.

2. Fill in information telling what each study means.
[[https://github.com/mslw/osirix-bids-output/blob/master/images/general%20mapping%20window.png]]
If a series with a given name occurs more than once for a given subject, run labels will be created if run number was not specified. If run number was specified by the user, a re-start of acquisition will be assumed and all sessions by the last will be descarded. Fill in minimum bold images to ignore bold runs with less than the given number of volumes (may be helpful in discarding re-started epi runs). Click save mapping and continue.

3. A summary of found series will be presented. Optionally check "Use compression" to write .nii.gz files and click "Export to BIDS". Wait as DICOMs are copied and dcm2niix is being called.
[[https://github.com/mslw/osirix-bids-output/blob/master/images/mapping%20summary%20window.png]]

4. The output folder has the following directory structure. Dicoms have been sorted into folders.
[[https://github.com/mslw/osirix-bids-output/blob/master/images/folder%20tree.png]]

5. BIDS folder of a single subject looks as follows. Note that there is some inconsistency within fmap folder and the json files come raw from dcm2niix.
[[https://github.com/mslw/osirix-bids-output/blob/master/images/subject%20tree.png]]