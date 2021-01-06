In *Project Page*, users could create their own projects with proper descriptions. 

![Project_Page_UI](images/Project_Page_UI.png)

The users could view *Creation date&time*, *number of images*, *model iteration number*, and *number of annotated objects* in the project:

- Creation date&time：Quick Annotator (QA) database records the creation time and date of the project. *Creation data&time* helps users to manage projects in QA better.
- \# of images: *\# of images* tells the user the number of images uploaded in the project.
- Model iteration \#: Let *N* refer to *Model iteration \#*. "N = -1" indicates that an autoencoder has not been initialized. See more about [autoencoder](https://github.com/choosehappy/QuickAnnotator/wiki/Image-List-Page#retrain-model-0). "N = 0" indicates that an autoencoder is available for the project. After uploading images and making annotations, the user could train a classifier that gives suggestions for annotations. *Model iteration \#*, *N > 0*, indicates the N<sup>th</sup> the deep learning model that the user has trained. 
- Object #: *Object #* indicates the number of annotated objects at the project level. 

QA *Project Page* provides a hyperlink to our Laboratory, [CCIPD](https://engineering.case.edu/centers/ccipd/). The users are welcomed to check our latest update.

Here is an animation to show how a user create a new project in QA.
<div align="center">
    <img src="images/Create_Project.gif"/>
</div>