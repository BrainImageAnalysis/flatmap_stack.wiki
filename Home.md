# Flatmap stacks for marmoset brain image data

You don't need to download the code to generate the flatmap stacks. This repository contains the code for generating the flatmap stack warping fields (See usage section below). You might only need to download the "flip_x.itk.aff.txt" file from this repository.

## What is a flatmap stack?
A flatmap extents cortical flatmaps with cortical depth. We created two kinds of mappings, based on two different, publicly available cortical marmoset flatmaps from the Marmoset Brain Mapping project [2], and the Brain/MINDS Atlas [6] (See references below). Click on the image below to see a demonstration video on youtube. You can find further details in our preprint [1].

[![Flatmap stack mapping](http://img.youtube.com/vi/xkoHHrGY6N0/0.jpg)](http://www.youtube.com/watch?v=xkoHHrGY6N0 "Flatmap stack mapping")


## Usage

### Prerequisite
Your image data must be aligned to one of these five marmoset brain reference image spaces


* Brain/MINDS Marmoset Connectivity Atlas  (STPT template space) (https://bia.riken.jp/doku.php?id=tools:bmca) [1]
* Marmoset Brain Mapping Atlas v3.0 (https://marmosetbrainmapping.org/atlas.html) [3]
* Marmoset Brain Mapping Atlas v2.0 (https://marmosetbrainmapping.org/atlas.html) [2]
* Marmoset Brain Connectivity Atlas (https://www.marmosetbrain.org/) [4,5]
* Brain/MINDS 3D Marmoset Reference Brain Atlas (https://dataportal.brainminds.jp/atlas-package-download-main-page/bma-2019-ex-vivo) [6]

The warping fields are made for the ANTs image registration toolkit (http://stnava.github.io/ANTs/). You need to install it. 

Then you need to download the warping field(s). You can download them from here: https://neurodata.riken.jp/id/20230630-001 (BMCR_v02/BMCR_extern/...../Flatmap_stack_mapping/....) . You might find further links and info on this website https://bmcr.brainminds.jp/ . 


* You need to download the flatmap stack warping fields from the "Flatmap_stack_mapping" folder.
* You need to download the flip_x.itk.aff.txt file from this repository.
* In case your images are NOT in the STPT template space, you need to download the warping field that maps from one of the other atlases to the STPT template space (archive folder: STPT_reference_image_space/##ATLAS##/trafo). 

### Howto warp an image from the STPT template space to a flatmap stack based on the Marmoset Brain Mapping Atlas flatmap

#### left hemisphere
<pre><code>
antsApplyTransforms -d 3 -v --float \
-i PATH_TO_YOUR_INPUT_FILE.nii.gz \
-o PATH_TO_YOUR_OUTPUT_FILE.nii.gz \
-t flatmap_stack_trafo_l_2.nii.gz \
-r flatmap_stack_trafo_l_2.nii.gz \
</code></pre>

#### right hemisphere

Similar to the previous case, but we first flip left and right hemisphere before warping.
<pre><code>
antsApplyTransforms -d 3 -v --float \
-i PATH_TO_YOUR_INPUT_FILE.nii.gz \
-o PATH_TO_YOUR_OUTPUT_FILE.nii.gz \
-t flatmap_stack_trafo_l_2.nii.gz \
-t  -t [flip_x.itk.aff.txt,1]
-r flatmap_stack_trafo_l_2.nii.gz \
</code></pre>


### Howto warp an image from the Marmoset Brain Mapping Atlas v2 template space to a flatmap stack based on the Marmoset Brain Mapping Atlas flatmap

Just add the warping field that maps to the STPT template space last.

<pre><code>
antsApplyTransforms -d 3 -v --float \
-i PATH_TO_YOUR_INPUT_FILE.nii.gz \
-o PATH_TO_YOUR_OUTPUT_FILE.nii.gz \
-t flatmap_stack_trafo_l_2.nii.gz \
-t MBM_2_STPT.h5 \
-r flatmap_stack_trafo_l_2.nii.gz \
</code></pre>


# References

1. Skibbe, et al. The Brain/MINDS Marmoset Connectivity Atlas: Exploring bidirectional tracing and tractography in the same stereotaxic space. bioRxiv. 2022.
2. Liu C, et al. Marmoset Brain Mapping V3: Population multi-modal standard volumetric and surface-based templates. 2021
3. Liu C, et al. A resource for detailed 3D mapping of white matter pathways in the marmoset brain. Nature Neuroscience. 2020
4. Majka P, et al. Open access resource for cellular-resolution analyses of corticocortical connectivity in the marmoset monkey. Nature Communications. 2020
5. Majka P,et al. Towards a comprehensive atlas of cortical connections in a primate brain: Mapping tracer injection studies of the common marmoset into a reference digital template. Journal of Comparative Neurology. 2016 
6. Woodward,et al.Brain/MINDS 3D Marmoset Reference Brain Atlas 2019 (DataID: 4520)  https://doi.org/10.24475/bma.4520
