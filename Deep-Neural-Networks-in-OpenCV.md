# Introduction to OpenCV and DNN
OpenCV (Open Computer Vision Library) is a powerful open-source library that provides a variety of tools used in the field of computer vision. Computer vision is a field of artificial intelligence that allows computers to process and interpret visual information in images and videos. OpenCV offers a range of complexity, from simple image processing to more advanced tasks like object detection and machine learning. Deep learning/Deep neural networks (DNN) are a subset of machine learning that aims to mimic the information processing network of the brain, instead of using predetermined algorithms. These neural networks are biologically inspired, the network is given data and is then able to learn, generalize, and even predict future events. The integration of DNNs into OpenCV allows users to utilize state-of-the-art deep learning models for various computer vision tasks, such as image classification, object detection, semantic segmentation, and more. 

<span style="color:red">[</span>Computer vision is a field of artificial intelligence that<span style="color:red">]</span> <span style="color:red">which</span> allows computers to process and interpret visual information in images and videos.

OpenCV itself doesn’t natively support training DNNs, however, it does allow you to integrate pre-trained deep-learning models. By using the ‘dnn’ module in OpenCV, users can load pre-trained deep learning models from popular frameworks like TensorFlow, Caffe, and PyTorch. Because OpenCV is highly optimized for Intel processors, you can achieve faster processing speeds on well-optimized systems. 

![bar-graph-image-classification-speed-comparison-on-cpu-using-different-frameworks](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/assets/48427000/3544cc46-7229-48fc-9bdc-9e102e8662a0)

You can see that OpenCV processing speeds are comparable to PyTorch and that it is much faster than TensorFlow. 

# Applications and Implementation of OpenCV DNN 
The DNN module in OpenCV has an extensive list of features and applications, including but not limited to: 

1. Image classification.
2. Object Detection.
3. Image segmentation.
4. Text detection and recognition.
5. Pose estimation.
6. Depth estimation.
7. Person and face verification and detection.
8. Person Reid.

In order to support the above applications, there are a variety of pre-trained models that need to be implemented into OpenCV. Unfortunately, all of these models are not supported by a single framework, so we need to install additional frameworks to accomplish all these tasks. To install pre-trained TensorFlow models, we need the model weights file and the protobuf.pbtxt file to configure the model. To install Torch and PyTorch, all you need are the pre-trained weight file. 

# Tutorial for Image Classification Using OpenCV DNN

In this tutorial, we will use a pre-trained model based on the Caffe framework, which has already been pre-trained with a huge dataset. This will allow for analysis of a varied range of images. 



Below is a high-level overview of how the DNN protocol approaches image classification: 

1. Load the class names text file and extract the necessary labels. 
2. Load the neural network
3. Load the image 
4. Propagate the image through the model and output results. 

We will use this image of a tiger and pass it through the model to test the model. 
![example-input-image-of-tiger](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/assets/48427000/a8cf429d-35fe-43b0-8161-b29a4b9805e9)


In this tutorial, we'll be utilizing Python, as it aligns with the programming language we’ve been using throughout the class. 

First, we must import the modules and load the class text files.

```
import cv2
import numpy as np

with open('../../input/classification_classes_ILSVRC2012.txt', 'r') as f:
   image_net_names = f.read().split('\n')
class_names = [name.split(',')[0] for name in image_net_names] remote 
```
Now, we have a list of all the pre-trained class names, properly separated into individual strings using the comma (',') as a delimiter. After this, we can load our pre-trained DNN model, which requires weight files and config files discussed above. 

```
model = cv2.dnn.readNet(model='../../input/DenseNet_121.caffemodel', config='../../input/DenseNet_121.prototxt', framework='Caffe')
```

The readNet() function from the DNN module which uses the weight file, config, and DNN framework we choose to use as function inputs. After loading the DNN framework, we must load the image and ensure it is the correct file format before pushing it through the neural network. 

```
image = cv2.imread('../../input/image_1.jpg')
blob = cv2.dnn.blobFromImage(image=image, scalefactor=0.01, size=(224, 224), mean=(104, 117, 123))
```

The blobFromImage() function is used to preprocess images before passing them through a neural network, conveniently encapsulating several preprocessing steps such as mean subtraction, channel swapping, and conversion to blob (a multi-dimensional array that matches the input requirements of the neural network). Finally, we can propagate the image through the model. 

```
model.setInput(blob)
outputs = model.forward()
```

Forward propagation of the image through the model requires us to set the input to the image, then the forward() command pushes the image through the model. The 'outputs' variable will contain the predictions for the image processing. At this point, the neural network processing is complete, and the information stored needs to be parsed. We need to extract the highest confidence class name and assign it to the image which is done with the following code block. 

```
final_outputs = outputs[0]
final_outputs = final_outputs.reshape(1000, 1)
label_id = np.argmax(final_outputs)
probs = np.exp(final_outputs) / np.sum(np.exp(final_outputs))
final_prob = np.max(probs) * 100.
out_name = class_names[label_id]
out_text = f"{out_name}, {final_prob:.3f}"
cv2.putText(image, out_text, (25, 50), cv2.FONT_HERSHEY_SIMPLEX, 1, (0, 255, 0), 2)
cv2.imshow('Image', image)
cv2.waitKey(0)
cv2.imwrite('result_image.jpg', image)
```

Our final result should look like this: 

![image-classification-result](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/assets/48427000/59449ee1-2cac-4583-ae05-ae3fda615439)

This shows that the Caffe framework can process the image and identify it as a tiger, with around 91% confidence. 

# References
https://learnopencv.com/deep-learning-with-opencvs-dnn-module-a-definitive-guide/

https://learnopencv.com/deep-learning-with-opencvs-dnn-module-a-definitive-guide/

https://pyimagesearch.com/2017/08/21/deep-learning-with-opencv/

https://github.com/opencv/opencv/wiki/Deep-Learning-in-OpenCV

////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
<span style="color:red">Sunay Comments</span>  
<span style="color:red">[</span>Text to consider deleting<span style="color:red">]</span>

# Introduction to OpenCV and DNN
OpenCV (Open Computer Vision Library) is a powerful open-source library that provides a variety of tools used in the field of computer vision. <span style="color:red">[</span>Computer vision is a field of artificial intelligence that<span style="color:red">]</span> <span style="color:red">which</span> allows computers to process and interpret visual information in images and videos. OpenCV offers a range of complexity, from simple image processing to more advanced tasks like object detection and machine learning. Deep learning/Deep neural networks (DNN) are a subset of machine learning that aims to mimic the information processing network of the brain, instead of using predetermined algorithms. These neural networks are biologically inspired, the network is given data and is then able to learn, generalize, and even predict future events. The integration of DNNs into OpenCV allows users to utilize state-of-the-art deep learning models for various computer vision tasks, such as image classification, object detection, semantic segmentation, and more.
 
#<span style="color:red">Intro needs some work in connecting the various ideas or dropping some. Right now you hop from specific to broad and back. SOmetime you can make things more concise by combining sentences, as I did with the first two, and help idea flow better together. Similarly, you need to better connect the Deep learning sentence to the previous sentences. It reads like a new intro right now.</span>  

OpenCV itself doesn’t natively support training DNNs, however, it does allow you to integrate pre-trained deep-learning models. By using the ‘dnn’ module in OpenCV, users can load pre-trained deep learning models from popular frameworks like TensorFlow, Caffe, and PyTorch. Because OpenCV is highly optimized for Intel processors, you can achieve faster processing speeds on well-optimized systems. 

#<span style="color:red">Does this make sense in intro? The focus on speeds is very detailed/specific for an intro section without establishing why it matters. You could either drop, or move the details lower and just briefly emphasize the optimization in the intro (to establish why OpenCV over other frameworks). Also, why might a framework that doesn't support training be useful?</span>  

![bar-graph-image-classification-speed-comparison-on-cpu-using-different-frameworks](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/assets/48427000/3544cc46-7229-48fc-9bdc-9e102e8662a0)

You can see that OpenCV processing speeds are comparable to PyTorch and that it is much faster than TensorFlow. 

# Applications and Implementation of OpenCV DNN 
The DNN module in OpenCV has an extensive list of features and applications, including but not limited to: 

1. Image classification.
2. Object Detection.
3. Image segmentation.
4. Text detection and recognition.
5. Pose estimation.
6. Depth estimation.
7. Person and face verification and detection.
8. Person Reid.

<span style="color:red">[</span>In order<span style="color:red">]</span> to support the above applications, <span style="color:red">[</span>there are<span style="color:red">]</span> a variety of pre-trained models <span style="color:red">[</span>that<span style="color:red">]</span> need to be implemented into OpenCV. <span style="color:red">[</span>Unfortunately, all of<span style="color:red">]</span> these models are not supported by a single framework, so we need <span style="color:red">[</span>to install<span style="color:red">]</span> additional frameworks <span style="color:red">[</span>to accomplish all these tasks<span style="color:red">]</span>. To install pre-trained TensorFlow models, we need the model weights file and the protobuf.pbtxt file to configure the model. To install Torch and PyTorch, all you need are the pre-trained weight file. 

#<span style="color:red">Unless you are going in depth into each of these applications, there is no need to list them. This section can be condensed down to a couple sentences at the start of the tutorial. Some sentence level concision editing as example above.</span> 

# Tutorial for Image Classification Using OpenCV DNN

In this tutorial, we will use a pre-trained model based on the Caffe framework, which has already been pre-trained with a huge dataset. This will allow for analysis of a varied range of images. 

#<span style="color:red">More concise: "We will use a Caffe framework model which has already been pre-trained with a huge dataset." - Focus on this in every section</span>  


Below is a high-level overview of how the DNN protocol approaches image classification: 

1. Load the class names text file and extract the necessary labels. 
2. Load the neural network
3. Load the image 
4. Propagate the image through the model and output results. 

We will use this image of a tiger and pass it through the model to test the model. 
#<span style="color:red"> Lot of "we will use". Also give more details on why this image and what are we doing with step 5. What is the model output? What are we looking for when we use this image?</span>  

![example-input-image-of-tiger](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/assets/48427000/a8cf429d-35fe-43b0-8161-b29a4b9805e9)


In this tutorial, we'll be utilizing Python, as it aligns with the programming language we’ve been using throughout the class. 

#<span style="color:red">Need another reason beyond this. There is a reason we use python in the class</span>  

First, we must import the modules and load the class text files.

```
import cv2
import numpy as np

with open('../../input/classification_classes_ILSVRC2012.txt', 'r') as f:
   image_net_names = f.read().split('\n')
class_names = [name.split(',')[0] for name in image_net_names] remote 
```
Now, we have a list of all the pre-trained class names, properly separated into individual strings using the comma (',') as a delimiter. After this, we can load our pre-trained DNN model, which requires weight files and config files discussed above. 

```
model = cv2.dnn.readNet(model='../../input/DenseNet_121.caffemodel', config='../../input/DenseNet_121.prototxt', framework='Caffe')
```

The readNet() function from the DNN module which uses the weight file, config, and DNN framework we choose to use as function inputs. After loading the DNN framework, we must load the image and ensure it is the correct file format before pushing it through the neural network. 

```
image = cv2.imread('../../input/image_1.jpg')
blob = cv2.dnn.blobFromImage(image=image, scalefactor=0.01, size=(224, 224), mean=(104, 117, 123))
```

The blobFromImage() function is used to preprocess images before passing them through a neural network, conveniently encapsulating several preprocessing steps such as mean subtraction, channel swapping, and conversion to blob (a multi-dimensional array that matches the input requirements of the neural network). Finally, we can propagate the image through the model. 

#<span style="color:red"> I'd suggest adding more detail on why we need these steps/inputs. While a lot is abstracted away using OpenCV, you should, at minimum, aim to provide some intuition/technical insight into why certain inputs/info are needed in code you refer to.</span>  
```
model.setInput(blob)
outputs = model.forward()
```

Forward propagation of the image through the model requires us to set the input to the image, then the forward() command pushes the image through the model. The 'outputs' variable will contain the predictions for the image processing. At this point, the neural network processing is complete, and the information stored needs to be parsed. We need to extract the highest confidence class name and assign it to the image which is done with the following code block. 

```
final_outputs = outputs[0]
final_outputs = final_outputs.reshape(1000, 1)
label_id = np.argmax(final_outputs)
probs = np.exp(final_outputs) / np.sum(np.exp(final_outputs))
final_prob = np.max(probs) * 100.
out_name = class_names[label_id]
out_text = f"{out_name}, {final_prob:.3f}"
cv2.putText(image, out_text, (25, 50), cv2.FONT_HERSHEY_SIMPLEX, 1, (0, 255, 0), 2)
cv2.imshow('Image', image)
cv2.waitKey(0)
cv2.imwrite('result_image.jpg', image)
```

Our final result should look like this: 

![image-classification-result](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/assets/48427000/59449ee1-2cac-4583-ae05-ae3fda615439)

This shows that the Caffe framework can process the image and identify it as a tiger, with around 91% confidence. 

#<span style="color:red"> Can have more details on how class prediction works and why there is a prob score, etc. Need a conclusion. Also needs to be clear from title and/or intro that this is a classification tutorial (and not covering many of the other application you mentioned).</span>  

# References
https://learnopencv.com/deep-learning-with-opencvs-dnn-module-a-definitive-guide/

https://learnopencv.com/deep-learning-with-opencvs-dnn-module-a-definitive-guide/

https://pyimagesearch.com/2017/08/21/deep-learning-with-opencv/

https://github.com/opencv/opencv/wiki/Deep-Learning-in-OpenCV

