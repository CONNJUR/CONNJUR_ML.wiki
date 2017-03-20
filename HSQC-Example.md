This is the first example case for the markup language.  It represents a fairly simple workflow.  The primary data collection event was an acquisition on a Varian NMR spectrometer on March 1, 2003.  The Varian file format is a directory - for our purposes, we have chosen to zip the directory to make it one bitstream.  

### Varian format
Within this directory are 6 files.  
* text - This is a required file with an arbitrary line(s) of text.  Equivalent to a "notes" section.  This can be embedded in XML.
* README - This is a more verbose textual description; however, this is a custom addition by Gryk.  Since it lacks univerality, it will be neglected for now.
* gNhsqc.c - This is a C program which implements the experiment on the spectrometer.  Should be stored as is.
* log - This is typically a two-line status that experiment was successful.  However, if anything went wrong, it is listed here.  The primary importance of this file is it provides a timestamp for data collection.
* fid - This is a binary file containing the experimental data.  It is a complicated format with multiple headers and footers surround data blocks. More information can be found at: [connjur.org](http://connjur.uchc.edu/docs/st/assumptions/).  This is mostly beyond the scope of LIS 562.
* procpar - This is a giant text file with the majority of metadata contained within. It is in a peculiar format as the metadata schema is defined along with the metadata itself.  Only a subset of this metadata is important from the viewpoint of NMRSWML.

### Step 1: Migration to NMRPipe
The first step in transformation was to migrate the file from Varian format to NMRPipe format.  That was done using the "22k_nhsqc_030302.conv" script.  This migration tool is part of the NMRPipe suite.  The parameterization of the tool contains much of the metadata of the migration.  A break from PREMIS, this step does both a migration (change in file format) as well as a decryption of the Rance-Kay encoding of the NMR data.

### Step 2: Data cleaning and transformation
The processing script "22k_nhsqc_030302.proc" is a csh script which implements a linear series of data transformation.  Each of these would be an event in the workflow with a surrogate dataset at each pipe ("|").  The final dataset is migrated to nmrview format and is in the spectra folder under the suffix .nv.

### Interpretation of processing script.  
This script has one "input" event at the start and one "output" event at the end.  However, along the path, intermediates are created at each "|".  There are two basic types of workflow operations:
1. mathematical operations which changes all of the data elements, but have no effect on the "structure" of the file (i.e. number of data elements, semantics of data, structure of file stream"
2. operations which add/subtract points or change the semantics of the data

Here is the interpretation of the workflow:

| Operation | Axis | Operation Type | Structural Metadata |
| --------- | ---- | -------------- | ------------------- |
| Solvent Suppression | x | type 1 | 1024 x 256; hypercomplex; time x time |
| Baseline Correction | x | type 1 | 1024 x 256; hypercomplex; time x time |
| Gaussian Apodization | x | type 1 | 1024 x 256; hypercomplex; time x time |
| Zero fill | x | type 2 | 2048 x 256; hypercomplex; time x time |
| Fourier Transform | x | type 2 | 2048 x 256; hypercomplex; frequency x time |
| Phase Correct | x | type 1 | 1024 x 256; hypercomplex; frequency x time |
| Baseline Correct | x | type 1 | 1024 x 256; complex; frequency x time |
| Extract | x | type 2 | 512 x 256; complex; frequency x time |
| Transpose | x->y | type 2 | 512 x 256; complex; frequency x time |
| Linear predict | y | type 2 | 512 x 512; complex; frequency x time |
| Sinebell Apodization | y | type 1 | 512 x 512; complex; frequency x time |
| Zero fill | y | type 2 | 512 x 1024; complex; frequency x time |
| Fourier Transform | y | type 2 | 512 x 1024; complex; frequency x frequency |
| Phase Correct | y | type 1 | 512 x 512; complex; frequency x frequency |
| Baseline Correct | y | type 1 | 512 x 512; complex; frequency x frequency |

* Input from file "22k_nhsqc_030302.pipe"  This only defines the input data port
* Output to file "22k_nhsqc_030302.ft2"  This only defines the output data port.


### Conversion Script

`var2pipe -in ./fid   \`
   `-xN           1024            -yN             256             \`
   `-xT            512            -yT             128             \`
   `-xMODE        Complex         -yMODE          Rance-Kay       \`
   `-xSW          6712.5357       -ySW            1800.0000            \`
   `-xOBS         499.8716        -yOBS           50.6515         \`
   `-xCAR         4.772           -yCAR           117.5           \`
   `-xLAB         1H              -yLAB           15N             \`
   `-ndim         2               -aq2D           States          \`
`-out ./22k_nhsqc_030302.pipe -verb -ov`


### Processing Script

`nmrPipe -in 22k_nhsqc_030302.pipe \`
`| nmrPipe -fn SOL -mode 1 -fl 16 -fs 1 -poly \`
`| nmrPipe -fn CBF -last 12 \`
`| nmrPipe -fn GMB -lb -7 -gb 0.1 -size 1024 -c 0.5 \`
`| nmrPipe -fn ZF -size 2048 \`
`| nmrPipe -fn FT -verb \`
`| nmrPipe -fn PS -p0 98 -p1 0 -di \`
`| nmrPipe -fn POLY -auto \`
`| nmrPipe -fn EXT -left -sw -verb \`
`| nmrPipe -fn TP \`
`| nmrPipe -fn LP -fb -ord 30 -x1 2 -xn 128 -pred 128 -fix -fixMode 1 -after \`
`| nmrPipe -fn SP -off 0.39 -end 0.98 -pow 2 -size 256 -c 0.5 \`
`| nmrPipe -fn ZF -size 512 \`
`| nmrPipe -fn FT -verb \`
`| nmrPipe -fn PS -p0 0 -p1 0 -di \`
`| nmrPipe -fn POLY -auto \`
`-out 22k_nhsqc_030302.ft2 -ov `

`nmrPipe -in 22k_nhsqc_030302.ft2 -verb \`
`| pipe2xyz -out 22k_nhsqc_030302.nv -nv `