## Introduction

The term "data" has come to mean many things in the modern world. Some would say that data is a collection of facts and information while others could state that it "exists" all around us. Data is present everywhere, and today, a simple click of a button on a smartphone can be translated as such. The scope of data science consists of techniques to extract values from data so that they can be given a variable to provide predictions, patterns, connections, relationships, and much more. In order to classify the copious amounts of ambiguous information, a method called K-Means clustering is widely utilized. K-Means is a clustering algorithm that iterates a set of '*n*' number of objects into clusters referred to as '*k*.' 

## Briefly Understanding The Process

In order to understand the algorithmic process of K-means, data can be broadly referred to as supervised or unsupervised. Supervised data sets are controlled in way where they are labeled so that they can be placed into categories. Unsupervised data are more ambiguous to define and can fall into too many categories. The K-means clustering method calls these categories '*k*', and data that fits into two or more of these labels would be quantified as sets of '*n*.' The sets go through four steps of iteration through the algorithm: initialization, classification, centroid calculation, and convergence [Fig. 1].

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/HanaKim/Kmeans_steps.png" width="550">\
[1] K-means Algorithm Steps

The algorithm initializes the number of clusters '*k*' with a data set containing '*n*'objects and repeats the process while classifying objects that are similar to one another. It takes the mean values as it calculates the similarities and 'clusters' them until there are no deviations left.

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/HanaKim/First%20Iteration.png" width="400">\
[2a] Initialization\
<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/HanaKim/Iteration%20B.png" width="500">\
[2b] Classification and Centroid Calculation\
<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/HanaKim/Iteration%20C.png" width="400">\
[2c] K-Means Convergence

Once converged, sets of unsupervised data are aligned to a taxonomic standard that can be applied to a multitude of real-world applications.

## Real-World Applications

Retail industries leverage K-means clustering heavily for marketing strategies, logistic optimization, statistical analysis, and more. Retailers often handle similar items that are often too difficult to organize into single designated categories. By grouping the overlapping customer preferences or historical sales attributes like price, styles, sales volumes, businesses are able to tailor goals and cater to their consumers[3]. They are able to identify popular inventory and can optimize store layouts to increase foot traffic and revenue. Online businesses can enhance product recommendation systems for consumers based on the data processed.
 
K-means clustering can also be incorporated with different processing techniques like image segmentation. Image processing alone can detect different shapes and areas within an image, but this wasn't enough when identifying cancer cells, tissues, and fluids as they appear similar to any other cell[4]. Different textures, varying by intensity, and other characteristics could not be isolated as well. K-means clustering provided a ground-breaking change in medical imaging such as MRI and CT scans as it opened possibilities to classify each pixel to a centroid. Consequently, object detection became more precise as the algorithm provided a preprocessing step to generate regions of focus for objects of interest. 

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/HanaKim/cancer-cell-segmentation.jpg" width="400">\
[4] Cancer Cell Image Segmentation

## Conclusion

In conclusion, over the course of seven decades (or more) that researchers have researched algorithms, there has not been a method that could compare to the K-means algorithm. This method of unsupervised learning seems limitless when applied across various applications. 

## References

[1] https://www.intechopen.com/chapters/66538<br/>
[2] https://journals.sagepub.com/doi/10.1155/2015/615740#:~:text=The%20k%2Dmeans%20clustering%20algorithm,Hartigan%20and%20Wong%20%5B4%5D.<br/>
[3] https://medium.com/data-and-beyond/customer-segmentation-using-k-means-clustering-with-pyspark-unveiling-insights-for-business-8c729f110fab#:~:text=K%2Dmeans%20clustering%20is%20a,are%20similar%20to%20each%20other.<br/>
[4] https://www.analyticsvidhya.com/blog/2019/04/introduction-image-segmentation-techniques-python<br/>