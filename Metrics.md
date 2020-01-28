# Metrics within PREMIS record
Storing provenance within a PREMIS record also provides the opportunity to record metrics for intermediates during the workflow execution. The sky is the limit for what types of measurements can be made; however, for our pilot implementation we have chosen to focus on spectral properties which can be measured regardless of the type of NMR experiment run, and regardless of the processing state of the data (e.g. time only, frequency only, interferograms).

Some measurements are global to the entire dataset (e.g. signal intensity or noise level) while others are relative to an axis of the dataset (e.g. resolution).  Our first implementation focuses on global metrics.

## Global Metrics

The two primary global metrics are signal intensity and noise level. As stated above, these measurements are made regardless of the processing state of the data. In order to efficiently estimate these two properties, all of the data in the dataset are sorted, and then the noise level is estimated as the inflection point in the sorted graph.  For example, the left figure shows a simple 1D NMR spectrum with peaks interspersed among noise. The right figure shows the sorted values (largest to smallest) with the approximate inflection point circled in red.  Once the noise level is estimated, than the average signal level above the noise can be estimated (orange circle).  The maximum signal level (green circle) is also recorded in the provenance record.

<img align="left" src="https://github.com/CONNJUR/CONNJUR_ML/blob/master/images/nmrspectrum_01.png" width = "360" hspace="55"> 
<img align="right" src="https://github.com/CONNJUR/CONNJUR_ML/blob/master/images/sortedvalues.png" width = "360" hspace="55">

As mentioned before, these metrics can be used regardless of the state of the data, albeit time, frequency or a mixture.  Shown below is an example using time-only (FID) data.  If normalized properly, the signal and noise intensity should not be affected through the Fourier Transform, something which can be verified by exploring the PREMIS record.

<img align="left" src="https://github.com/CONNJUR/CONNJUR_ML/blob/master/images/fid.png" width = "360" hspace="55"> 
<img align="right" src="https://github.com/CONNJUR/CONNJUR_ML/blob/master/images/fid_sort.png" width = "360" hspace="55"> 