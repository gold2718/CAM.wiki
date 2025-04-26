## Updating CAM from NCAR (ESCOMP/CAM)

The basic steps are:
1. Decide which CAM tag you wish to update to (`<end_tag>`)
1. Find the CAM tag which NorESMhub/CAM is currently updated to (`<start_tag>`)
1. Create an update branch from the head of the `noresm_develop` branch
1. For each tag from `<start_tag>` to `<end_tag>`:
    1. Checkout each file from the ESCOMP/CAM tag, except for protected files
    1. Add any new files to the update branch
    1. Remove any removed files from the update branch (except for protected files)
    1. Create a new commit with the following log information
        - Use the ESCOMP/CAM author for the commit
        - Use the ESCOMP/CAM date for the commit
        - Include a note about the ESCOMP/CAM tag name for the commit
        - Include the original ESCOMP/CAM commit log message
1. For each protected file
    1. Note the differences in the ESCOMP/CAM versions of the file (e.g., use `git diff` or `git difftool`)
    1. Carefully incorporate these differences into the NorESM version of the file
1. Update the Oslo Aero external
    1. For each file in src_cam follow the steps for protected files above but use the original CAM source file changes as a guide
    1. Apply any necessary interface changes to files in src.
        - Always look at changes in src/chemistry/modal_aero/aero_model.F90
1. Update the PUMAS external with changes from ESCOMP/PUMAS
    1. Find changes in versions from the .gitmodules file between the `<start_tag>` and the `<end_tag>`
1. Understand and document every namelist change
    1. Make sure that all changes to be adopted by NorESMhub/CAM are included either in namelist_defaults_cam.xml or in the appropriate use case files. Some correspondences to check:
        - 1850_cam_lt.xml &#8594; 1850_camnor_lt_osloaero.xml
        - 1850_cam_lt.xml &#8594; 1850_camnor_lt_tropmam4
        - hist_cam_lt.xml &#8594; hist_camnor_lt_osloaero
        - hist_cam_lt.xml &#8594; hist_camnor_lt_tropmam4
        - ?? &#8594; 2000_camnor_osloaero
        - ?? &#8594; 2000_camnor_tropmam4
