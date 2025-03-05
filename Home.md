
# Welcome to the PanelCheck wiki!

# Installation

## For Mac iOS
1. Make sure you have **Mac iOS High Sierra** (or a later version) as operating system
2. Download PanelCheck from right hand side on this [Github page](PanelCheck https://github.com/MikkelValdemar/PanelCheck-MacOS) or from this this older version [Github page](https://github.com/CPHFOOD/PanelCheck) 
3. Unzip and place the entire folder somewhere on your computer (e.g. Desktop or Applications) 
4. Go to /PanelCheck-master/PanelCheck and Ctrl+mouse-click on the icon. Choose "Open" followed by "allow". OBS: If you double-click the security settings will probably not allow you to open the content. 

## For Windows
1. Go to the [Sourceforge webpage](https://sourceforge.net/projects/sensorytool/) and download the .exe file
2. Install program via double-clicks and other normal installation procedures.  

# Import data
PanelCheck allows .cvs, .txt, .xls and .xlsx data formats. Simply use File/Import/... to point at the file you want to analyse and import it. Initially you will be asked on the organisation of the data. I.e. which coloumn that refer to samples, assessors and replicates, and whether to import all attributes (coloumns) found in the data sheet.

# Initial inspections
After import of the data, initial inspection can be done highlighting various aspects of the data. For instance a Lineplot of the consistency in scorering the same sample across all attributes all assessors can be done from "Univariate"/"Line Plots"/"Sensory Data"/"Bread 1"/"Overview Plot" 

![](https://github.com/CPHFOOD/PanelCheck/blob/master/figs/LineplotPC.png) 

Revealing one panel per assessor with replicates as lines (in this case two - blue and dotted red) 

![](https://github.com/CPHFOOD/PanelCheck/blob/master/figs/Lineplot.png)

# Mean and standard deviation
From "Univariate"/"Mean & STD Plots"/"Sensory Data"/"Overview Plot (assessors)" the mean and std for each assessor (panel) each attribute (x-axis) are shown. 

![](https://github.com/CPHFOOD/PanelCheck/blob/master/figs/MeanStd.png)

# PCA
From "Consensus"/"Sensory Data"/"PCA Correlation Loadings", the correlation loadings between the different attributes are highlighted: 
![](https://github.com/CPHFOOD/PanelCheck/blob/master/figs/PCAcorrload.png)
For instance, the attributes "Salt-t", "Bread-od" and "Tough" seems to be correlated. One can switch between the components to be visualized using the arrow-bottom at the bottom of the page.  

# Statistical analysis 
To appear

## Inference plot
To appear