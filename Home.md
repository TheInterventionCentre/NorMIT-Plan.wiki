Welcome to the NorMIT-Plan wiki!

NorMIT-plan is designed to support the pipeline of taking pre-operative liver images and creating 3D models from them, then using them to plan a liver resection.

This extention for Slicer currently contains two modules:
* [Vessel Segmentation](https://github.com/TheInterventionCentre/NorMIT-Plan/wiki/Vessel-Segmentation)
* [Resection Planning](https://github.com/TheInterventionCentre/NorMIT-Plan/wiki/Resection-Planning)

The extension can be [built](https://www.slicer.org/wiki/Documentation/Nightly/Developers/Build_Module) against a compiled version of Slicer 4.8, and then linked in the Slicer settings under "additional module paths":
_Path/To/Build_/NorMIT-Plan/lib/Slicer-4.8/qt-loadable-modules

The modules should then be available under NorMIT-Plan in the modules dropdown:

![](https://data.kitware.com/api/v1/file/5a3d71398d777f5e872f7575/download?contentDisposition=inline)

It should, in the future, also be able to download a binary of Slicer that contains the extension [here](http://normit.no/nedlasting/). However, the version currently available for download is old and does not contain the vessel segmentation module. 

We currently compile and run tests using CircleCI (when new commits are pushed) and the results of the tests are uploaded to the dashboard seen [here](http://my.cdash.org/index.php?project=NorMIT-Plan+Extension).

