# DL4JRA WIKI

Tutorial videos can be referred [here](https://www.youtube.com/playlist?list=PLbWsVSnWrGu-gcjabtTsqRLRh3Mh5LR2o). (Dated May 2022)

***

## **DL4JRA Features**
![image](https://user-images.githubusercontent.com/95666299/156282607-31ff749e-a879-41ce-9be5-6dabcaeaadbd.png)
- [CPU/GPU Backend Switching](#cpugpu-backend-switching)
- [Dataset Generation Through Webcam](#dataset-generation-through-webcam)
- [Construct Neural Network & Segmentation & ReTrain Pretrain model for object detection ](#constructing-neural-network--segmentation)
- [Object Detection using Pretrained Model (Tiny YOLO)](#object-detection-using-pretrained-model-tiny-yolo)
- [Object Classification Deployment](#object-classification-deployment)
- [MQTT Signaling and Output](#mqtt-signalling-and-output)


## **CPU/GPU Backend Switching**
For enabling different backends at runtime, users can set the priority with the environment via environment variable
<!-- omit in toc -->
### **Windows (cmd)**
```
> SETX BACKEND_PRIORITY_CPU [NUMBER]
> SETX BACKEND_PRIORITY_GPU [NUMBER]
```
To check which backend is used, the simplest approach is to look the at the "Backend section" located in "NN & Segmentation & Retrain Pretrained Model", "Object Detection" and "Object Classification" page.
![image](https://user-images.githubusercontent.com/95666299/156283023-975244b3-1add-440b-9241-b9ca6c2d75f0.png)

**GPU setup (Optional)**

Follow the instructions below if you plan to use GPU setup.

Install CUDA and cuDNN Requirements:
* CUDA 10.2
* cuDNN 7.6.5

CUDA and cuDNN can be downloaded from [here](https://developer.nvidia.com/cuda-10.2.0-download-archive) and [here](https://developer.nvidia.com/rdp/cudnn-archive). Step by step installation guides can be found [here](https://docs.nvidia.com/deeplearning/sdk/cudnn-install/index.html). <br />
Dependencies are needed to be included into Maven project if we wish to use GPU for training. Follow the links below for instructions in details.
   - [ND4J backends for GPUs](https://deeplearning4j.konduit.ai/multi-project/explanation/configuration/backends#nd-4-j-backends-for-gpus-and-cpus)
   - [Using Deeplearning4J with cuDNN](https://deeplearning4j.konduit.ai/multi-project/explanation/configuration/backends/cudnn#using-cudnn-via-deeplearning-4-j)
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
Three components:<br />
- [Neural Network](#--neural-network)<br />
- [Segmentation](#--segmentation)<br />
- [ReTrain pretrained model for Object Detection](#--retrain-pretrained-model-for-object-detection)<br />
- [Controls and Demos](#--controls-and-demos)<br /><br />

### - Controls and Demos
**Controls**<br /> 
- drag and drop nodes from tool panel to canvas.
- double click on dropped nodes to configure details.
- click on any dropped nodes, and backspace to delete any drop nodes.
- click on CONSTRUCT button to run the network built.
- Export node can be added for [Neural Network](#--neural-network) and [ReTrain pretrained model for Object Detection](#--retrain-pretrained-model-for-object-detection) components.
- below image shows where is CONSTRUCT button and Export node are located:
![image](https://user-images.githubusercontent.com/95666299/156285524-92a4f07f-bfb6-4c3a-bdab-3d547437cd3c.png)

### - Neural Network
Nodes for this component:<br />
![image](https://user-images.githubusercontent.com/95666299/156284916-bff12d6b-c76d-4a9f-b337-c0454cd0c64d.png) <br />
- **StartNode Auto-Split, Training StartNode Image, Validating Startnode Image**: <br />
This is to start the process to iterate your image dataset. If you have Training and Validating dataset, use Training Startnode for Training dataset and Validating startnode for Validating Dataset. If you have one whole folder of your dataset, you can use the Auto-Split startnode to make DL4JRA to auto-split your model to 80:20; 80% for Training and 20% for Validating.
- **Load DS**:
Stands for Load Dataset, you can specify the path of your dataset with the node, set the dimension, number of labels in your dataset and batchsize. *If you encounter a memory related error, you can lower down the number of batchsize.
- **Image preprocess nodes (Flip, Rotate, Resize)**:<br />
The purpose of Image preprocess nodes is to give variation of dataset for your image classification model. 
<br /> * **'Flip'** node will flip your images, according to the axis you set. There's flipping through both X & Y axis or X or Y axis.
![image](https://user-images.githubusercontent.com/78520309/165877624-fb1dc73d-074f-4254-8681-7a4547228cc6.png)
<br /> * **'Rotate'** node will rotate your images, according to the angle you have set.<br />
![image](https://user-images.githubusercontent.com/78520309/165877873-fc8dedd5-a66a-4a39-802b-c3fdb3832eed.png)
<br /> * **'Resize'** node will resize your images, according to the dimension you set in the configuration.
![image](https://user-images.githubusercontent.com/78520309/165878269-30a16c7e-bf40-43ee-b4ac-717fbf7792b1.png)<br />
- **Training Startnode CSV and Validation Startnode CSV**: <br />
Similar to image inputs training and validating startnode, use this nodes to command DL4JRA to start the data iterator for CSV inputs.
- **Load TimeSeries CSV**:<br />
This node is to specify the path of your datasets for your time-series CSV files. Specify the number of labels you have in the CSV and numskiplines is to specify the row number of where you want the neural network to skip. This can be used in situations where you have a header because the header is not related to the data for the machine learning. *Ensure that your data in CSV are all in numerical values.<br />
![image](https://user-images.githubusercontent.com/78520309/165882415-28aab06d-e786-40a6-9f57-fda8080fdbf0.png)

- **Load Numerical CSV**:
This node is to specify the path of your dataset for your general CSV. Specify the number of labels you have in the CSV and numskiplines is to specify the row number of where you want the neural network to skip. This can be used in situations where you have a header because the header is not related to the data for the machine learning. In fractiontrain, you can specify the ratio for training and the rest will be used for validating. Example: 0.8 means 80% used for training and the rest 20% is used for validating. *Ensure that your data in CSV are all in numerical values.<br />
![image](https://user-images.githubusercontent.com/78520309/165881957-05e37dac-ae61-438d-a15f-ad1fe2a393c4.png)<br />

![image](https://user-images.githubusercontent.com/95666299/156284922-68e9a59f-8c67-4198-87fa-df60b88d1bc0.png)<br />
- **Multilayer (S)**: 
This is the start node for Multilayer network. Use this to specify that this process is a multilayer process.
- **Multilayer Config**: 
To configure the multilayer network.<br />
![image](https://user-images.githubusercontent.com/78520309/165882911-a7fd82fc-7d74-422c-992f-74056f125bcc.png)<br />
**Seed**: Seed in machine learning means the initialization state of a pseudo-random number generator. If you use the same seed in another machine/computer, you will get exactly the same pattern of numbers.<br />
**Learning rate**: To specify the learning rate for the model. 0.001 is default.<br />
Optimization Algorithm: An optimization algorithm is a procedure which is executed iteratively by comparing various solutions till an optimum or a satisfactory solution is found. Stochastic Gradient Descent(SGD) is default.<br />
**Convolution Mode**: Sets the convolution mode for convolutional layers, which impacts padding and output sizes. Truncate is default. <br />
**Activation Function**: Activation function in a neural network defines how the weighted sum of the input is transformed into an output from a node or nodes in a layer of the network. RELU (Rectified Linear Unit) is default.<br />
**Weight Init(Initialization)**: Weight initialization is a procedure to set the weights of a neural network to small random values that define the starting point for the optimization (learning or training) of the neural network model. Xavier is default. <br />
**Gradient Normalization**: Normalization is a data pre-processing tool used to bring the numerical data to a common scale without distorting its shape. <br />

- **Convolutional Layer** :
<br />![image](https://user-images.githubusercontent.com/78520309/165908598-66b24d26-294f-467b-abb3-455cb6ec4d91.png)<br />
**KernelX and KernelY**: Kernel is a filter that is used to extract the features from the images. You can read [this article](https://medium.com/codex/kernels-filters-in-convolutional-neural-network-cnn-lets-talk-about-them-ee4e94f3319) to understand further about Kernels. 2 is default.<br />
**StrideX and StrideY** : Stride is a parameter of the neural network's filter that modifies the amount of movement over the image or video. 1 is default. <br />![Visualization of how stride in CNN works.](https://qph.fs.quoracdn.net/main-qimg-84e2348d6dc2712ff2bb17262486232b) <br />
**PaddingX and PaddingY** : Padding refers to the amount of pixels added to an image when it is being processed by the kernel of a CNN. Padding is added to the outer frame of image in order to allow more space for the filter to cover. Adding padding to an image allows CNN to give a more accurate analysis of the image. 0 is default. <br />
**Nin and Nout** : NIn|(Node In) and NOut|(Node out). Nodes are like neurons in our brains. Node is a computational unit that has one or more weighted input connections, a transfer function that combines the inputs in some way, and an output connection. Read [this article](https://machinelearningmastery.com/how-to-configure-the-number-of-layers-and-nodes-in-a-neural-network/) to understand further about NOut. 10 is default. <br />
**Dropout** : Dropout are the regularization technique that is used to prevent overfitting in the model. Dropouts usually not advised to use after the convolution layers and usually used after dense layers of network. 0 is default. <br />
**BiasInit** : For ReLU non-linearities, some people like to use small constant value such as 0.01 for all biases because this ensures that all ReLU units fire in the beginning and therefore obtain and propagate some gradient. However, it is not clear if this provides a consistent improvement (in fact some results seem to indicate that this performs worse) and it is more common to simply use 0 bias initialization. [Quoted from CS231n](https://cs231n.github.io/neural-networks-2/)<br />

- **Subsampling Layer**: Sub-sampling is a method to downsample feature maps as we move along the network. <br />

- **Dense**: Dense layer is a layer that fully connected with its preceding layer which means the nodes of the layer are connected to every node of its preceding layer. This is the most commonly used layer. <br />

- **Output**: Output layer, the final layer for the convolutional neural network mode. <br />
![image](https://user-images.githubusercontent.com/78520309/165909035-2ea9c130-edfc-43a9-b6d0-4223cbb353cb.png)<br/>
**Activation Function**: Activation for this layer should be 'Softmax'. <br />
**NOut**: NOut for this layer should **be the same number as number of labels of your dataset**.<br />
- **Local Response Normalization Layer**: Local Response Normalization Layer implements the lateral inhibition which is to subdue its neighbouring nodes to normalized the excited nodes. Read this article to [learn more](https://prateekvjoshi.com/2016/04/05/what-is-local-response-normalization-in-convolutional-neural-networks/). <br />
- **Image Input Configuration**: 
<br />![image](https://user-images.githubusercontent.com/78520309/165913311-8069b48f-f912-47a5-acd5-279dd7d12154.png) <br />
**Channels**: A channel in this context is the grayscale image of the same size as a color image, made of just one of these primary colors. For instance, an image from a standard digital camera will have a red, green and blue channel. A grayscale image has just one channel. Default is 3, for 3 colour channels which is RGB.<br />
- **MultiLayer Construct**: The final node to command DL4JRA to start constructing the network as the nodes arranged. <br />

![156284942-8fb0c51c-c831-4709-9846-82da23b4539f](https://user-images.githubusercontent.com/78520309/167331508-b096668a-3bfa-41a4-91b1-3ab81cad337a.png)<br />
* **ComputationGraph Startnode**: This is the start node for Computation Graph network. Use this to specify that this process is ComputationGraph network process. <br />
* **ComputationGraph Config**: To configure the computationgraph network. <br />
* **Add Input**: A list of strings telling the network what layers to use as input layers. trainFeatures is the default. Advisable to leave it as default.<br />
* **Set Output**: A list of strings telling the network what layers to use as output layers. predictActivity is the default. Advisable to leave it as default.<br />
* **Convolutional**: Convolutional layer configuration, read above to understand what does the configuration meaning and what it does. Advisable to leave it as default. <br />
* **LSTM**: LSTM (Long-Short Term Memory) layer learns long-term dependencies between time steps in time series and sequence data. Advisable to leave it as default.<br />
* **Rnn Output Layer**: The final/output layer's configuration for ComputationGraph network.<br />
![image](https://user-images.githubusercontent.com/78520309/167347546-2a682e11-a395-44e3-b749-835a4aa4c91f.png)<br />
**RNN format**: For array manipulations. Options available are NCW and NWC, which stands for: (N)umber of samples, (W)idth (or sequence length) and (C)hannels. <br />
**NIn**: Place nIn the same value as previous nOut to ensure all nodes are connected.<br />
**NOut**: Number of out nodes for output layer equals to the number of labels we have in the dataset.<br />
* **ComputationGraph Construct**: The final node to command DL4JRA to start constructing the network as the nodes arranged. <br />

**How it works? There are two parts:**<br />
`Work with data [load and preprocess(optional)] -> Contrust the Neural network for evaluation (train and validate)`<br />

**1) Work with data [load and preprocess(optional)].** <br />
DL4JRA supports two types of data, either image data or CSV data. <br />
If the train and validation folders are separate then construct sequence as below: <br />
> `train start node -> image pre process nodes (if needed) -> load DS noded -> data iterator node`<br />
> `test start node -> image pre process nodes (if needed) -> load DS noded -> data iterator node`<br />
![image](https://user-images.githubusercontent.com/95666299/153831360-4c6f5173-1162-4e73-83d7-f6b12b9a262d.png)


If data comes in all in one folder without having being split into train and validation, construct sequence as below. <br /> <br />
Do ensure that:
1. the number of images in each folder are roughly similar. Having some folders with very few images will cause images in other folders to be deleted, and may lead to a mismatch of the number of labels between the test and train dataset if there are insufficient images to evenly split between them
2. that there sufficient images so that the images can be split into test and train, yet also be of sufficient numbers so that meaningful characteristics can be extracted from them <br />

> `start node auto split-> image pre process nodes (if needed) -> load DS noded  -> data iterator node`<br />
![image](https://user-images.githubusercontent.com/95666299/153830987-66dc0952-f916-47b1-8273-ae3a92910729.png)<br />
![image](https://user-images.githubusercontent.com/78520309/160369171-17da476b-d271-4d68-bd94-d5fd732ba100.png)<br />

**Load Dataset node (for DATASETS for NN)**
* Image inputs <br />
In **PATH**, enter full file address of the parent file that contains files of images, with the label as the name of folder.<br />
Example: <br />
> ![image](https://user-images.githubusercontent.com/78520309/160576800-892f3654-b651-4e52-a849-dd2a31bee9cf.png) <br />
> ![image](https://user-images.githubusercontent.com/78520309/160576974-008936c7-ca11-408f-9a6c-7b987b4089ef.png) <br />

* CSV inputs <br />
In **PATH**, enter full file address of the parent file that contains features CSV file and labels CSV file.<br />
> ![image](https://user-images.githubusercontent.com/78520309/160577215-f50ab86f-10e3-41fb-9857-114b240f54c1.png) <br />

**NUMCLASSLABELS** refer to the number of labels for the dataset. Value of labels must be in numeric.<br />
**NUMSKIPLINES** refer to the row in the CSV that you wish to skip, for example data header cannot be process during training. You can leave it 0 if there is no row of CSV that wish to skip. <br />
> ![image](https://user-images.githubusercontent.com/78520309/160371199-d23bd5f1-9105-4869-bc1c-aa8a92aa5e39.png)


**2) Construct the Neural network for evaluation (train and validate).**<br />
DL4JRA also supports two types of network configuration, Multilayer Configuration or ComputationGraph Configuration. Both are used for construction and does similar works just required input parameters are a little different. <br /><br />
_a). Multilayer Configuration Network_ <br />
> `MultiLayer(S) ->  MultiLayer Config -> ... layer nodes ... -> OutputLayer node -> I.Type node -> Multilayer Construct node -> Train -> Validate -> Export node `<br /> 
![image](https://user-images.githubusercontent.com/95666299/153836735-fdcda6c2-083e-4173-8faa-7df8a840c505.png)<br /> 
NOTE: Nodes name after being dropped to the canvas shows different name as before when it was on tool bar.<br /> 

_b). ComputationGraph Configuration Network_ <br />
> `ComputationGraph (S) ->  ComputationGraph Config -> Add Input node -> Set Output node -> ... layer nodes ... -> Rnn OutputLayer node -> ComputationGraph Construct node -> Train -> Validate `<br />
![image](https://user-images.githubusercontent.com/95666299/154034629-cb233b21-d3e4-478e-ad82-b9bcfb7e39d1.png)
NOTE: Nodes name after being placed on the canvas show different names compared to when they are on the toolbar.<br /> <br />

**Demo Neural network classifier construction for object detection with videos**<br /> 
How to construct? link to [DEMO.](https://drive.google.com/file/d/1a0_c9MN0yBg0oeqbqmL_s_diExg0XmSi/view?usp=sharing)<br /> 
How to use? link to [DEMO.](https://drive.google.com/file/d/1AIcnxx9oglnFjHwYhw5J8YzUq8vBbx78/view?usp=sharing)<br /> 

### - Segmentation<br /> 
Nodes for this component:<br />
![image](https://user-images.githubusercontent.com/95666299/156284748-8546ba78-14e7-44f9-b728-e54a8e6b084f.png) <br />
* **Segmentation (S)**: This is the start node for Segmentation network. Use this to specify that this process is Segmentation network process. <br />
* **Import Unet**: U-Net is a semantic segmentation technique, one of the earlier deep learning segmentation models. Read [here](https://arxiv.org/abs/1505.04597) to understand further about U-Net model. Use this node to import the U-Net model into the network flow. <br />
* **Configure FineTune**: This node will finetune the model, and you can set the random number generator seed in this configuration node. <br />
* **Configure Transfer Learning**: To configure the U-Net for the dataset we have set. <br />
![image](https://user-images.githubusercontent.com/78520309/167360949-78394d48-85be-4703-b676-e0e276c1498a.png) <br />
**nInName**: The name of the layer that responsible for the node input. Default is conv2d_1. As there is only one nIn name input, **nIn** should be 1(default) too.<br />
* **Set Output**: This node is to set the output layer for the segmentation model. <br />
![image](https://user-images.githubusercontent.com/78520309/167363688-693b802e-4587-4e38-bec0-f4e49c9a9941.png) <br />
**OutputName**: is the name of the output layer. Default is predictActivity. If you faced an error in regards of 'predictActivity', please change it to 'output' (small letters) <br />
* **Build Transfer Learning**: The final node to command DL4JRA to start building the transfer learning process following how the nodes are arranged. <br />

![image](https://user-images.githubusercontent.com/78520309/167364806-c7eee5cc-6001-44b4-ae9a-2afcc0baa908.png)<br />
* **Data Start Node**: This node is to start the process of loading and iterating your image dataset for your segmentation training process.
* **Setup Iterator**: To configure the data iterator. <br />
![image](https://user-images.githubusercontent.com/78520309/167366771-b9d5624c-6397-4567-8c9f-1bd15307e050.png)<br />
**Path**: This is where you can put the location address of your dataset folder. <br />
**BatchSize**: To specify how many number of samples that will be passed through to the network at one time. Default is 2. <br />
**TrainPerc**: The percentage ratio for dividing the dataset for training and validating purposes. Default is 0.8. <br />
**Channels**: Default is 1, for grayscale. Segmentation only works with grayscale image, so it is advisable to let it be 1. <br />
* **Generate Iterator**: The node to tell DL4JRA to start the iterator process. <br /><br />
Note for **Path**:<br />
1. If you have a sample data from .deeplearning4j, please change the path to the parent file of your dataset.<br /> 
For example: 
> [your home directory].deeplearning4j\data\data-science-bowl-2018\data-science-bowl-2018\data-science-bowl-2018-2\train\inputs 
<br /> 
Where [your home directory] is the path to your home directory.
<br />

2. if you would like to use your own images, please set up your dataset in folders as follows:
```bash
└── [parent-folder]
    ├── inputs
    └── [mask-folder-name]
```
Where [parent-folder] and [mask-folder-name] are user determined folder names. Place the masks in [mask-folder-name] and input the folder name in the node configurations "maskFolderName" like below.
<br />

3. Mask name should follow the following naming convention [name-of-original-image]_mask.png .<br /><br />

**How it works? It consist of two parts also:**<br />
`Building Transfer Learning -> Load data and evaluation (train and validate) `<br />
**1) Building Transfer Learning.** <br />
> `Segmentation(S) ->  Pretrained Model node -> Configure FineTune node -> Configure Transfer Learning node -> Add CnnLossLayer node -> Set Output node -> Build Transfer Learning node `<br /> 
![image](https://user-images.githubusercontent.com/95666299/153973860-b06a0d69-1baf-4395-ba59-749549c69581.png)<br />

**2) Load data and evaluation (train and validate).**<br />
> `Data Start node ->  Setup Iterator node -> Generate Iterator node -> Train (TrainNN or Train No Ui) -> Validate `<br /> 
![image](https://user-images.githubusercontent.com/78520309/167375900-6e2c4c39-6a10-4492-a9c5-94508054e7f5.png)
<br />

**Demo Segmentation construction with screen shots**<br /> 

Using all nodes in [Segmentation](#--segmentation) to duplicate the same network from [Segmentation sample](https://github.com/CertifaiAI/cdle-traininglabs/tree/main/dl4j-cv-labs/src/main/java/ai/certifai/solution/segmentation/car):<br /> 

Networks duplicated using DL4JRA:
![image](https://user-images.githubusercontent.com/95666299/153975676-e79b1093-2fce-4fb7-afa5-bd4521b7a95a.png)<br /> 

Configuration on each node (double click to configure nodes on canvas) that requires user's input:<br /><br />
Configure FineTune node -> ![image](https://user-images.githubusercontent.com/95666299/153976410-290fc8dc-aba2-4e96-bb43-ea2f41a9f9d3.png)<br />
![image](https://user-images.githubusercontent.com/95666299/153975779-94051326-7fc2-477e-9951-47a4f215f354.png)<br />

Configure Transfer Learning node ->![image](https://user-images.githubusercontent.com/95666299/153976640-88f9abce-134d-45d6-a518-2aabd79109ed.png)<br />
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

<br />

Other than that please set the rest of the settings as indicated in the following images. 
<br />
<br />
<br />
  
![image](https://user-images.githubusercontent.com/72961684/158554203-0129d902-fee9-48dd-89b9-6b63cf8cfef5.png)

<br />
<br />


Train node ->
![image](https://user-images.githubusercontent.com/95666299/153977496-55df9a43-980b-47c3-945d-4f13a015c929.png)
<br />
![image](https://user-images.githubusercontent.com/95666299/153977456-1ac4004c-013a-44d1-8fb6-a86ed158805e.png)<br />

`NOTE: nodes are has not been explained with screenshots but were in the duplicated network screenshot does not requiring user's input`

### - ReTrain pretrained model for Object Detection<br /> 
Nodes for this component:<br />
![image](https://user-images.githubusercontent.com/78520309/167762310-41655243-1e49-466f-a5d8-32547683bc03.png) <br />
* **Train & Test**: To start the train and test process of the transfer learning. You can specify the number of epochs of the training process.<br />

![image](https://user-images.githubusercontent.com/95666299/156284800-19e7af72-1fc4-4862-9588-f5a357bf7b2c.png)<br />
* **Dataset ODetection (S)**: To start the data iterator for Object Detection dataset. <br />
* **Load Dataset ODetection**: To load and configure the dataset for iteration.<br />
![image](https://user-images.githubusercontent.com/78520309/167592181-dcef216b-8953-4804-9170-fe0fcc657188.png) <br />
**trainPath & testPath**: The address of your folder location for train folder and test folder. Object Detection dataset is a bit different to CNN dataset. <br />
![image](https://user-images.githubusercontent.com/78520309/167592694-2fb6987d-d2d1-47e0-90cc-4464f01a24e6.png)<br />
The format of files arrangement as follows:
```bash
└── [parent-folder]
    ├── images files
    └── [annotations folder]
```
Inside the annotations folder are PascalVOC annotations folder of the images file. The annotations files' name is the same as the name of the images files. <br />
* **Dataset Iterator ODetection**: The node to tell DL4JRA to start the iterator process. <br />

![image](https://user-images.githubusercontent.com/78520309/167757910-a74a0efc-d586-4ca7-b100-25ea71145347.png)<br />
* **StartNode(s)** : This is the start node for Object Detection Pretrained network. Use this to specify that this process is Object Detection Pretrained model process.<br />
* **Import New TinyYolo** : This node is to import TinyYolo model and structure to start the transfer learning process by using TinyYOLO as the base model. <br />
* **Import Yolo2**: This node is to import YOLOv2 model and structure to start the transfer learning process by using YOLOv2 as the base model. <br />
* **Load Existing Model**: This node is to import the existing custom TinyYOLO model that we have trained earlier. <br />
* **Configure Transfer Learning**: To configure the learning process, you can specify the learning rate for your model to train with. <br />


**How it works? It consist of two parts also:**<br />
`Object Detection Dataset -> Train Pretrained model `<br />

**1) Object Detection Dataset.** <br />
> `Dataset ODetection(S) ->  Load Dataset ODetection node -> Dataset Iterator Odetection node <br />`
![image](https://user-images.githubusercontent.com/95666299/156282549-3b7fadff-5bb2-4982-a4b0-9d36413f613e.png)<br />

**2) Train Pretrained model.**<br />
> `StartNode(S) ->  Import New TinyYOLO node __OR__ Load Existing TinyYOLO node -> Configure Transfer Learning node -> Train & Test node ` -> Export NN node<br /> 
![image](https://user-images.githubusercontent.com/95666299/156281955-51f62311-a073-4040-ad53-4166408b51c6.png)<br /><br />

***
##  Object Detection using Pretrained Model (Tiny YOLO)
Watch the first [DEMO](https://drive.google.com/file/d/13cNP4LdTMTxUCRvD4vAovGpvZcEGIc2W/view?usp=sharing) about Object Detection with original TinyYOLO.<br />
The second [DEMO](https://drive.google.com/file/d/11i4D2Q8s8bbqDW95oN8_c-HvtbOO1lJN/view?usp=sharing) about Object Detection with Retrained TinyYOLO in DL4JRA. <br />
Here, [an earlier DEMO](https://drive.google.com/file/d/1VPqH6k6Tfm1CZUKhCaRd2RQPznwGOGYk/view?usp=sharing) about Object Detection with  original TinyYOLO, this video contained how LOGGING button works.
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

## **MQTT Signaling and Output**

**What is MQTT?** <br />
MQTT is a simple messaging protocol, designed for constrained devices with low bandwidth. So, it's the perfect solution to exchange data between multiple IoT devices. <br />
Current protocol used: [EMQX](https://www.emqx.io/)

For files generation (Dataset Generated Screenshots and Logging file): <br />
1. Make a 2nd tab, one with Generate Dataset menu, one with MQTT Signalling.
2. Click on "Add Configuration" button, a yellow menu box will come out.
> ![image](https://user-images.githubusercontent.com/78520309/161182975-1dbd75a8-1021-4418-87c2-f7bf34732abb.png)
3. Click connect. *Disclaimer: EMQX protocol is an open-source/public protocol. Be wary with what you are sharing if you are opening the webcam. 
4. Copy the Signal path and navigate to the MQTT tab. Paste the path to the destination box.
5. Click signal and you will see that the Dataset Generation have screenshot the image and saved in the set address for the generated dataset.
6. Same concept applies to generating logging file in object detection and object classification.

Using DL4JRA to show output in another IoT device: <br />
The broker address can be placed into EMQX with the destination name.
1. Navigate to Object Detection menu.
2. Configure everything that are needed first, (model, train/test dataset path, etc.)
3. Scroll down until you see Output. Click "Add Configuration".
4. Click "Start" for streaming and click "connect" on Output Configuration.
5. An output stream will show up at the IoT device that have been set up with the protocol broker path.

Watch a [DEMO](https://drive.google.com/file/d/1q5W4WJ1chJealcWQ1v3FkqZ0568MXw9V/view?usp=sharing) about MQTT Signaling in DL4JRA.
