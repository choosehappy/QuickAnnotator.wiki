### Annotation Page UI
Quick Annotator (QA) *Annotation Page UI* mainly consists of [Navigation Bar](#Navigation_Bar) (red rectangle), [Notification Window](https://github.com/choosehappy/QuickAnnotator/wiki/Image-List-Page#notification-window), [Information Window](#Information_Window) (blue rectangle), [Annotation Window](#Annotation_Window) (green rectangle), and the Image tile. 

The user makes annotations on this page. Several common image annotation tools aid in this process, such as brushes and erasers of various sizes, along with polygon style annotation tools and region filling tools. A deep learning model can be trained after a certain amount of training, and testing samples are added to the dataset. The *Annotation Page* will update to show the deep learning output. User switches layers to view or hide the annotation/prediction result.
We are presenting a brief introduction to each function.
![Annotation Page UI](images/Annotation_Page_UI.png)

#### Navigation Bar <a name="Navigation_Bar"></a>
---
The *Navigation Bar* consists of function buttons, layer switches, and status indicators. 

![Annotation Page Navigation Bar](images/Annotation_Page_Navigation_Bar.png)

##### function buttons:
<a name="Retrain_DL"></a> - *Retrain DL*: after the user uploads some annotations to the dataset (at least on the train set and one testing set), the user could use the annotation data to train a classifier. Users can make annotations and upload annotation data in [*Annotation Window*](#Annotation_Window)(more details about making annotation). When the training process is finished, a u-net model can be applied to make suggestions that can be accepted or modified. 
There are two options for *Retrain DL*: *From base* is to apply the annotation dataset on the autoencoder (model 0); *From the last* is to apply
the annotation dataset on the last previous model, which can be used when the previous model gives satisfied prediction already.

- *Download*: the user can export *Trained DL*, *DL Result Image*, *Human Annotation Image*, and *Annotation Statistics*. *Train DL* is the download link for the latest trained model
(path file). *DL Result Image* is to download the binary prediction mask on the image, where white areas represent regions of interest. *Human Annotation Image* is to download the annotation mask of the current image. *Annotation Statistics* is to download the statistical results of the image annotation data. Note: the column header of the results match with the label in the database file. 

- *Previous image*, *Next image*: a user could go to the previous/next image in the image list without exiting the page.
##### layer switches <a name="layer_switches"></a>:
Users can use these layer switches to decide what to look at on the annotation page. All switches have related short cut keys.
- *Image Information (I)*: the switch for the information box with short cut key *I*.
- *Annotation (Q)*: the switch for *annotation layer* with short cut key *Q*; see gif demo.
- *Prediction (W)*: the switch for *prediction layer* with short cut key *W*; see gif demo.

Note: When hiding the *annotation layer* from the [*layer switches*](#layer_switches), the user can not make annotations in [*Annotation Window*](#Annotation_Window). When making manual annotation or revising the prediction, the user can use [*layer switches*](#layer_switches) frequently to compare the difference between prediction/annotation results with the original images.

![Annotation Page Layer Switch](images/Annotation_Page_LayerSwitch.gif)

##### status indicators:
The "traffic light" status indicators reveal how the program runs in the backend to some extent. The status indicators have *green*, *yellow*, and *red* colors representing *Done*, *Running*, and *Not available*. The *green* light indicates the related feature/function is ready to use; the *yellow* light indicates the related feature/function is in the process of running; the *red* light indicates there is an error happening when running the related feature/function in the backend.

QA could communicate with users through these traffic lights:
- *Model*: indicates whether the classifier is ready or not. As the user presses the *Retrain DL*, the *Model* light turns from *green* to *yellow*; the classifier is ready to the user, the *Model* light turns from *yellow* to *green*. If an error happens in the backend when training the model, it will turn "red" to notify the user.
- *Superpixel*: indicates whether the superpixel segmentation is ready in the backend. See details about [superpixel](#Superpixels). When opening a new image, the *Superpixel* light shows *yellow* and will turn *green* when the superpixel feature is ready to use.
- *Prediction*: indicates whether there is a prediction layer ready for the user to modify. When a new *Model* is ready (turning to green), the *prediction* will turn to *yellow*, generating the prediction layer suggested by the new model. A few seconds later, the *Prediction* turns *green*, indicating that the new model's annotation suggestion is ready to use.

#### Information Window <a name="Information_Window"></a>
---
The *Information Window* contains metadata information for the image tile. 

![Annotation Page Information_Window](images/Annotation_Page_Information_Window.png)

It shows *project name*, *Image name*, and *Image size*. The *crop size* can adjust the size of the selection rectangle, and the *Zoom factor* can zoom in/out the annotation page. The user can view the image annotation percentage as well.

![Annotation Page Information_Window_gif](images/Annotation_Page_Information_Window.gif)

The user can toggle the *information Window* in the [*layer switches*](#layer_switches). When the user closes the *Information Window* with the *X*, it will appear on the [*layer switches*](#layer_switches).
#### Annotation Window <a name="Annotation_Window"></a>
---
*Annotation Window* (green rectangle) is where the user makes annotation by adaptively utilizing various annotation tools provided by QA. First, the user selects a square region loaded into the high magnification *Annotation Window*. The user then annotates positive regions in turquoise and non-target areas in fuchsia using common image markup tools. Training and Testing annotations are outlined with yellow and green color border respectively.

After annotating at least 2 patches (1 *Training* and 1 *Testing*), the user can train a DL classifier to generate annotation suggestions in the white overlay. The user may then import the classifier’s suggestions into the annotation window and edit, if needed, before accepting. See demos for these processes [here](#import_annotations).

![Annotation Page Annotation_Window](images/Annotation_Page_Annotation_Window.png)


The follows are 12 function buttons in *Annotation Window* with associated hot keys and hyperlinks to detailed introductions: <img src="images/pencil.png" style="display: inline-block;"  width="20"/> [*Freehand* (A)](#Freehand), 
<img src="images/magicwand.png" style="display: inline-block;"  width="20"/> [*Superpixels* (S)](#Superpixels), 
<img src="images/flood.png" style="display: inline-block;"  width="20"/> [*Flood fill* (D)](#Flood_fill), 
<img src="images/eraser.png" style="display: inline-block;"  width="20"/> [*Eraser* (F)](#Eraser), 
<img src="images/import.png" style="display: inline-block;"  width="20"/> [*Import DL result into annotator* (G)](#import_annotations), 
<img src="images/upload.png" style="display: inline-block;"  width="20"/> [*Upload complete annotation* (H)](#Upload_complete_annotation), 
<img src="images/positive.png" style="display: inline-block;"  width="20"/> [*Annotate positive region* (Z)](#Annotate_positive_region), 
<img src="images/negative.png" style="display: inline-block;"  width="20"/> [*Annotate negative region* (X)](#Annotate_positive_region), 
<img src="images/unknown.png" style="display: inline-block;"  width="20"/> [*Annotate unknown region* (C)](#Annotate_positive_region), 
<img src="images/undo.png" style="display: inline-block;"  width="20"/> [*Undo* (V)](#Undo), 
<img src="images/redo.png" style="display: inline-block;"  width="20"/> [*Redo* (B)](#Undo), 
<img src="images/reset.png" style="display: inline-block;"  width="20"/> [*Reset* (N)](#Undo). 

- *Freehand* (A)<a name="Freehand"></a>: in *Freehand* mode, the user can delineate the boundary of the primitives by moving the mouse 

![Annotation Page Annotation_Window_Freehand](images/Annotation_Page_Annotation_Window_Freehand.gif)

- *Superpixels* (S)<a name="Superpixels"></a>: A superpixel is defined as a group of adjacent pixels sharing similar characteristics in terms of chromatic, texture, or deep learned feature values. QA provides *Superpixels* mode, which enabled one-click selection for a subset of primitives, 
notably improving annotation efficiency. 

In our demo, the *Superpixel boundaries* can be toggled by *right-click*. 

![Annotation Page Annotation_Window_Superpixel](images/Annotation_Page_Annotation_Window_Superpixel.gif)

- *Flood fill* (D)<a name="Flood_fill"></a>: The user can annotate a closed set of images with one click in *Flood fill* mode.

![Annotation Page Annotation_Window_Flood](images/Annotation_Page_Annotation_Window_Flood.gif)

- *Eraser* (F)<a name="Eraser"></a>: The user can de-annotated pixels with erasers of different sizes provided in *Eraser* mode.

![Annotation Page Annotation_Window_Eraser](images/Annotation_Page_Annotation_Window_Eraser.gif)

- *Import DL result into annotator* (G)<a name="import_annotations"></a>: *Import* button is on the right of *Eraser*. When the user has trained a DL classifier to generate suggestions for annotations (white overlay), the user may then *import* the classifier’s suggestions into the annotation window and edit.
- *Upload complete annotation* (H)<a name="Upload_complete_annotation"></a>: The user can *upload* the annotated patches into *training* or *testing* dataset. These datasets will be used for training deep learning (DL) classifiers. See more about *Retrain DL* [here](#Retrain_DL).

![Annotation Page Annotation_Window_Import](images/Annotation_Page_Annotation_Window_Import.gif)


- *Annotate positive region* (Z)<a name="Annotate_positive_region"></a>, *Annotate negative region* (X), and *Annotate Unknown region* (C): Under these modes, 
the user could annotate pixels with different labels. The user annotates regions of interest as *positive region*, marking non-primitive regions as *negative region*. QA also provides the option of marking an area as an *unknown region* when users could not identify a region.
- *Undo* (V), *Redo* (B), and *Reset* (N)<a name="Undo"></a>: QA also keeps track of the user's annotation operations. Therefore, the user could
easily *Redo*, or *Undo* any annotations if annotating some unintended areas. Also, the user can remove all annotations in the annotation window by the *Reset* button.
 
![Annotation Page Annotation_Window_Redo_Undo](images/Annotation_Page_Annotation_Window_Redo_Undo.gif)

Note: Quick Annotator provide *Annotate Unknown region* for some uncertain regions. The user could have difficulty deciding the labeling during annotation due to images' quality, users' experience, etc. For an example of nuclei annotations, it may be difficult for a user to decide whether the object in the red circle is a nucleus or not. Thus, the user could annotate this object into *unknown* to optimize the classifier performance.

![Annotation Window_Unknown](images/Annotation_Window_Unknown.png)
