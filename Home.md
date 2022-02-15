# DL4JRA WIKI

***

<br><br>
## **DL4JRA Features**
![image](https://user-images.githubusercontent.com/95666299/153817834-b9aa7d10-59bb-4061-92b2-2e41db143646.png)
- [CPU/GPU Backend Switching](#cpugpu-backend-switching)
- [Dataset Generation Through Webcam](#dataset-generation-through-webcam)
- [Constructing Neural Network & Segmentation with drag and drop features](#constructing-neural-network--segmentation)
    - [Controls, node details and constructing newtworks using DL4JRA](#network-samples-using-dl4jra-duplicates-network-from-cdle-tranninglabs)
- [Object Detection using Pretrained Model (Tiny Yolo or Yolo v2 from Zoo Model)](#network-samples-using-dl4jra-duplicates-network-from-cdle-tranninglabs)
- [Object Classification Deployment](#object-classification-deployment)
- [MQTT Signalling and Output](#mqtt-signalling-and-output)


## **CPU/GPU Backend Switching**
For enabling different backends at runtime, users can set the priority with the environment via environment variable
<!-- omit in toc -->
### **Windows (cmd)**
```
> SETX BACKEND_PRIORITY_CPU (NUMBER)
> SETX BACKEND_PRIORITY_GPU (NUMBER)
```
To check which backend is used, the simplest approach is to look the at the "Backend section" located in "NN & Segmentation", "Object Detection" and "Object Classification" page.
![image](https://user-images.githubusercontent.com/95666299/154024740-4d359d60-5fb7-4846-aff3-61d960fc46e5.png)

<br><br>

***

## Dataset Generation Through Webcam
Watch a [DEMO](https://drive.google.com/file/d/1wDlsO9H4agwKgXQEYtUcKj568qrJj8q6/view?usp=sharing) about dataset generation using DL4JRA.
1. Navigate to "GENERATE DATASET" section from main page.
2. Configure the dimension (width & height) of images, number of image to take and the location (directory) to save.
3. Select a camera/webcam/video source.
4. Click on Screenshot button.

![image](https://user-images.githubusercontent.com/95666299/153818820-de114f37-d15e-4f1f-94da-08bdc37b5289.png)
<br><br>

***

## Constructing Neural Network & Segmentation
### Neural Network
**How it works? There are two parts:**<br />
`Work with data [load and preprocess(optional)] -> Contrust the Neural network for evaluation (train and validate)`<br />

**1) Work with data [load and preprocess(optional)].** <br />
DL4JRA supports two types of data, either image data or CSV data. <br />
Sometime train and validation folders are seperate then construct sequence as below:<br />
> `train start node ->  load DS noded -> image pre process nodes (if needed) -> data iterator node`<br />
> `test start node ->  load DS noded -> image pre process nodes (if needed) -> data iterator node`<br />
![image](https://user-images.githubusercontent.com/95666299/153831360-4c6f5173-1162-4e73-83d7-f6b12b9a262d.png)

If data comes in all in one folder without being splitted into train and validation. Then construct sequence as below:<br />
> `start node auto split->  load DS noded  -> data iterator node`<br />
![image](https://user-images.githubusercontent.com/95666299/153830987-66dc0952-f916-47b1-8273-ae3a92910729.png)

**2) Contrust the Neural network for evaluation (train and validate).**<br />
DL4JRA also supports two types of network configuration, Multilayer Configuration or ComputationGraph Configuration. Both are used for construction and does similar works just required input parameters are a little different. <br /><br />
_a). Multilayer Configuration Network_ <br />
> `MultiLayer(S) ->  MultiLayer Config -> ... layer nodes ... -> OutputLayer node -> I.Type node -> Multilayer Construct node -> Train -> Validate -> Export node `<br /> 
![image](https://user-images.githubusercontent.com/95666299/153836735-fdcda6c2-083e-4173-8faa-7df8a840c505.png)<br /> 
NOTE: Export node can only be used in Multilayer config network & nodes name after droping to the canvas shows different name as before when it was on tool bar.<br /> 

_b). ComputationGraph Configuration Network_ <br />
> `ComputationGraph (S) ->  ComputationGraph Config -> Add Input node -> Set Output node -> ... layer nodes ... -> Rnn OutputLayer node -> ComputationGraph Construct node -> Train -> Validate -> EvaluateModel `<br />
![image](https://user-images.githubusercontent.com/95666299/153837436-0e878e39-cc0c-4430-9ee2-3d05c80ea8b6.png)<br />
NOTE: EvaluateModel node can only be used in ComputationGraph config network & nodes name after droping to the canvas shows different name as before when it was on tool bar.<br /> 

### Segmentation<br /> 
**How it works? It consist of two parts also:**<br />
`Building Transfer Learning -> Load data and evaluation (train and validate) `<br />
**1) Building Transfer Learning.** <br />
> `Segmentation(S) ->  Pretrained Model node -> Configure FineTune node -> Configure Transfer Learning node -> Add CnnLossLayer node -> Set Output node -> Build Transfer Learning node `<br /> 
![image](https://user-images.githubusercontent.com/95666299/153973860-b06a0d69-1baf-4395-ba59-749549c69581.png)<br />

**2) Load data and evaluation (train and validate).**<br />
> `Data Start node ->  Setup Iterator node -> Generate Iterator node -> Train -> Validate `<br /> 
![image](https://user-images.githubusercontent.com/95666299/153974316-1715a012-70fc-49c1-8e60-b50b8102bf83.png)


### Network samples using DL4JRA duplicates network from [cdle-tranninglabs](https://github.com/CertifaiAI/cdle-traininglabs)<br /> 
**Controls**<br /> 
- drag and drop nodes from tool panel to canvas.
- double click on dropped nodes to configure details.
- click on any dropped nodes, and backspace to delete any drop nodes.
- click on CONSTRUCT button to run the network built.
![image](https://user-images.githubusercontent.com/95666299/154024976-ddf116ee-2070-42d1-b91d-b5ff16b710c4.png)


**1). Segmentation**<br /> 

Using all nodes shown below to duplicate the same network from [Segmentation sample](https://github.com/CertifaiAI/cdle-traininglabs/tree/main/dl4j-cv-labs/src/main/java/ai/certifai/solution/segmentation/car):<br /> 
![image](https://user-images.githubusercontent.com/95666299/153975521-92d79a30-d650-4796-8204-ab8273f2089d.png)
![image](https://user-images.githubusercontent.com/95666299/153975539-aca73bf5-c793-45e4-9769-526725eb4146.png)<br /> 

Networks duplicated:
![image](https://user-images.githubusercontent.com/95666299/153975676-e79b1093-2fce-4fb7-afa5-bd4521b7a95a.png)<br /> 

Detail information on each node that requires user's input:<br />
Congfiure FineTune node -> ![image](https://user-images.githubusercontent.com/95666299/153976410-290fc8dc-aba2-4e96-bb43-ea2f41a9f9d3.png)<br />
![image](https://user-images.githubusercontent.com/95666299/153975779-94051326-7fc2-477e-9951-47a4f215f354.png)<br />

Congfiure Transfer Learning node ->![image](https://user-images.githubusercontent.com/95666299/153976640-88f9abce-134d-45d6-a518-2aabd79109ed.png)<br />
![image](https://user-images.githubusercontent.com/95666299/153976209-9377cfaa-2d7f-4bdc-b336-9de5886d621e.png)
![image](https://user-images.githubusercontent.com/95666299/153976252-1b6ca51e-dc0c-49b3-9683-324e71180aa9.png)<br />

Add CnnLossLayer node ->
![image](https://user-images.githubusercontent.com/95666299/153976990-7d21cdf0-b809-4277-978d-4ee6ac9e98f2.png)
<br />
![image](https://user-images.githubusercontent.com/95666299/153976327-068e1777-c31a-4a16-ae93-91efd7ebbbeb.png)<br />

SetOutput node ->
![image](https://user-images.githubusercontent.com/95666299/153977086-6f33c24d-46d1-4c06-9cea-3d5e82691c0b.png)
<br />
![image](https://user-images.githubusercontent.com/95666299/153977055-5cfd7874-7884-4c80-be76-5736cef3ca66.png)<br />

Setup Iterator node ->
![image](https://user-images.githubusercontent.com/95666299/153977215-830818e6-460d-4bd1-b5f4-b712761572b1.png)
<br />
![image](https://user-images.githubusercontent.com/95666299/153977140-731d84ae-6734-4d9e-978f-cd8d6217a4f6.png)
![image](https://user-images.githubusercontent.com/95666299/153977191-a64760ac-c1e8-4609-889d-1dbb2169e9ce.png)
<br />

Train node ->
![image](https://user-images.githubusercontent.com/95666299/153977496-55df9a43-980b-47c3-945d-4f13a015c929.png)
<br />
![image](https://user-images.githubusercontent.com/95666299/153977456-1ac4004c-013a-44d1-8fb6-a86ed158805e.png)<br />

`NOTE: nodes are has not been explained with screenshots are not requiring user's input`


***


##  Object Detection using Pretrained Model (Tiny Yolo or Yolo v2 from Zoo Model)
![image](https://user-images.githubusercontent.com/95666299/153983941-4eedabd3-ca87-4d3d-8d66-d52d24a0a854.png)
First user has to select either Tiny Yolo or Yolo v2 as model. Select any cam device.<br />
Then select one of the three mode STREAMING or LOGGING. RECORDING can be started after streaming starts and user can download the recording through DOWNLOAD RECORDING button <br />
Video before detection will be shown in middle block, after detection will be shown at the right block.


***

## Object Classification Deployment
**This component only support Multilayer networks.**
Watch a [DEMO](https://drive.google.com/file/d/1RsEc3KXIONwwNwuCv_lyxfs1fPiTvP5P/view?usp=sharing) about image classification deployment in DL4JRA.
1. Change the "PATH TO CLASSIFIER" to the file (classifier) location. Users can train and export model through the [CNN](#convolution-neural-network) section.
2. Click the UPDATE button and wait the server to load the target model.
3. Configure settings
    - Change the input width and height to the dimension of training dataset of the classifier
    - Set the name of labels (in alphabetical order)
4. Select a camera/webcam/video source.
5. Hit on START streaming button to start classification.
![image](https://user-images.githubusercontent.com/95666299/154020953-bfc1b47c-cdbf-4c63-bf59-c62283c6a530.png)
<br><br>

***

## **MQTT Signalling and Output**
Watch a [DEMO](https://drive.google.com/file/d/1q5W4WJ1chJealcWQ1v3FkqZ0568MXw9V/view?usp=sharing) about MQTT Signalling in DL4JRA.
