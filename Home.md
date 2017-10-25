Welcome to the HWS-Perkin-DR wiki!

## 25 October 2017

Testing was run on a completely different computer with new data and directories. Some problems and new ideas came up:
* The interactive question should mean the program is either asking the user for every needed type of image or it is searching for every needed type of image by itself not both.
* Don't look or ask for new darks with exposure times less than 30 seconds.
* Dark frames should not be scaled when the standard deviation of a frame is greater than the mean of the frame.
* The directories of which the darks, biases, and flats are found in should be written into the header of the modified image. 
* Check the size of the image array when first read in, if not the typical size, skip it.
* Ask if already modified light images should be overwritten or should be skipped.
* Show path options to data directory then ask for path if not in options. 

## 11 October 2017

* Sorts dark frames by exposure times. Science frames are correct by the master dark frame with the closest exposure time. If there is no dark with with the same exposure time, scaling is used. Modified science frames are written out as new .fits files in a subdirectory called 'modified images'. 
* Created a second script that analyzes and histograms the master flats. Histograms are saved as a pdf in the same director along with a statistical summary of each filter.
NEED TO DO:
* Write out the master bias, flat, and dark frames to the 'modified images' directory.
* When given a directory to use, search in nearby directories for missing calibration images. (maybe make as new script?)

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

