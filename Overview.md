# Getting Started
**Ensure the code is running on your system**
1. Clone or download the repository  
1. Run the *pycgm_embed.py* file
1. Check the *SampleData* folder for a newly created *.csv* results file

**Change the file to calculate**
1. Open the *pyCGM_Helpers.py* file
1. Modify/Add a file directory and name
1. Change the loading value in *main()* function of the *pycgm_embed.py* file

## Setting up the calculation
Besides the pyCGM code, the three types of data needed are:
1. A dictionary of subject measurements that correspond to the PlugInGait naming conventions from a vsk file
1. An ordered list of data for a static trial where each index is a frame, and each frame contains a dictionary of marker names with a xyz value.
1. An ordered list of data for a dynamic trial where each index is a frame, and each frame contains a dictionary of marker names with a xyz value.

While this data can be passed directly to the `calcAngles()` function in _pycgmCalc.py_, there are some easy helper functions that will load the data from a _.vsk_ file, formated _.csv_ file, and _.c3d_ file through the _pycgmIO.py_ module. 

The global axis is defined differently in each file.  Therefore you can change the rotation of the global axis before calling the `calcAngles()` function like so: 

`calSM['GCS'] = pycgmStatic.rotmat(x=0,y=0,z=180)`

## Static Calibration
There are some automatic switches that will happen based on the data used. 

* If the ASIS to Trocanter distances are not 0, the values will be used.  Otherwise they will be calculated.
* If the Inter ASIS distance is not 0 it will be used, otherwise it is averaged from the static trial. 
* If there is no Knee/Ankle width value or it is set to 0, it will be calculated by the MKN and MMA markers. 
