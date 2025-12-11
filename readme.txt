# Example Code for HST Image Registration

This repository contains example notebooks demonstrating how to perform rough image registration for HST images of DESJ0007-4434 using computer vision methods. 

**Note:** This is different from the image registration implemented through the multi-band lens modeling workflow (which I made for modeling PISCO and can be used to many more multi-band and multi-instrument datasets). This example focuses on preparing cutouts and stacking images for visualization and further alignment.

---

## Files

1. **create_HSTtemplate_DESJ0007-4434.ipynb**  
   - Creates an HST template for DESJ0007-4434.
   - Steps included: 
     - Load F140W image
     - Preprocess (normalize, optional log scaling)
     - Define template cutout

2. **stack_HST_DESJ0007-4434.ipynb**  
   - Uses the template to generate a rough F200LP cutout and visualize stacking.
   - Steps included:
     - Rough template matching using OpenCV
     - Extract F200LP cutout based on template position
     - Adjust pixel scale for visualization
     - Prepare images for subsequent alignment (e.g., with `astroalign`)

---

## Usage

- Run the notebooks sequentially: first `create_HSTtemplate_*.ipynb`, then `stack_HST_*.ipynb`.
- For multiple objects or different image prefixes, a separate script can be created to automate processing by replacing the `image_prefix`.

---

## Requirements

- Python 3.x
- numpy
- matplotlib
- OpenCV (cv2)
- copy
- astroalign (for later alignment, not included in these notebooks)
