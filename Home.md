# DL4JRA WIKI

***

## FIVE MAIN COMPONENTS
![image](https://user-images.githubusercontent.com/95666299/153817834-b9aa7d10-59bb-4061-92b2-2e41db143646.png)
- Dataset Generation Through Webcam.
- Constructing Neural Network & Segmentation with drag and drop features.
- Object Detection using Pretrained Model (UNET from Zoo Model)
- Object Classification Deployment
- MQTT Signalling and Output


***

## Dataset Generation Through Webcam
![image](https://user-images.githubusercontent.com/95666299/153818820-de114f37-d15e-4f1f-94da-08bdc37b5289.png)
A straight foward page, where user could edit the image width and height and use a cam to generate images and save it into the location desired.


***

## Constructing Neural Network & Segmentation with drag and drop features.
### Neural Network
**How it works? There are two parts:**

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
NOTE: Export node can only be used in Multilayer config network & nodes name after droping to the canvas shows different name as before when it was on tool bar.

_b). ComputationGraph Configuration Network_ <br />
> `ComputationGraph (S) ->  ComputationGraph Config -> Add Input node -> Set Output node -> ... layer nodes ... -> Rnn OutputLayer node -> ComputationGraph Construct node -> Train -> Validate -> EvaluateModel `<br />
![image](https://user-images.githubusercontent.com/95666299/153837436-0e878e39-cc0c-4430-9ee2-3d05c80ea8b6.png)<br />
NOTE: EvaluateModel node can only be used in ComputationGraph config network & nodes name after droping to the canvas shows different name as before when it was on tool bar.

