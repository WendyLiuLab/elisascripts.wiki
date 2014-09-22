# elisascripts

## Image analysis workflow

1. Capture live/dead and ELISA montages with Micro-Manager
1. Stitch live/dead images together with Fiji
1. Correct uneven illumination in ELISA images with `normalize_bg.py`
1. Stitch corrected ELISA images together with `stitch.py`
1. Manually identify matching landmarks in the stitched ELISA and live/dead images and save paired ROIsets with Fiji
1. Run `id_singlets.py` against the live/dead image to find single cells in wells
1. Run `register_elisa.py` against the ELISA image to measure the intensity of spots corresponding to wells containing singlets
1. Plot results