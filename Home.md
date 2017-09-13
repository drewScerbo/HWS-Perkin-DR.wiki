Welcome to the HWS-Perkin-DR wiki!

## 13 September 2017

* Add legend to the histogram plot and record the fraction of pixels that are outside of 0.9-1.1 (print that on the histogram screen).   Calculate the standard deviations of the histograms and print on the plot for long term monitoring.   Save the histograms and the relevant info to a plot page for diagnostic plots.
* make master dark frames of different exposure times  -- STILL WORKING ON THAT
* apply the correct dark frame to each science frame
* implement scaling if the exposure times don't match science frames
* Use a different script to read in the master flat fields that you have created from the data processing program.  Plot the histogram and then find the best fitting model parameters of a 2-gaussian model that fits the histogram data of each flat field.  The model parameters will be the center, width, and relative height of the two gaussians that make up the histogram.  Then hard code the model parameters into the data processing script and use those values to overplot a line on top of each histogram for that filter.  The line represents the standard distribution of flat field pixel values from early 2017.  If we process new data, the histograms that you produce with the data processing code will be compared to the model generated from early 2017.  We can monitor changes in the flat field over time in this way.     
* Photometry of Stars.   This might be helpful  http://www.adass.org/adass/proceedings/adass98/mighellkj/  and http://cds.cern.ch/record/428221/files/0002435.pdf and DAOPhot paper. 

## 6 September 2017

Drew showed me his working data reduction code in R.
    	Todo List:
* correct the normalization of the flat field   DONE
* plot the histogram to check that it is working  DONE
* make master dark frames of different exposure times  DONE
* apply the correct dark frame to each science frame
* implement scaling if the exposure times don't match science frames



