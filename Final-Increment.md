# Project title  
Traffic sign recognition  
# Team Leader  
Chris Munns  
# Team members  
Chris Munns  
Elizabeth Nastoff  
Ashish Sharma  
# The story of your project   
* Who - This project is aimed towards helping drivers by creating an AI capable of recognizing traffic signs.
* What - The problem we are looking to solve with this project is to create an AI capable of making driving safer by recognizing traffic signs.
* When - A shift towards automation and towards self driving cars in the coming future will require AI to be able to recognize traffic signs to create safe driving conditions. 
* Where - Our dataset uses German street signs for traffic sign recognition.
* Why - Usage of AI can help eliminate user error and lower the rate of car crashes and could potentially help lower costs in areas such as car insurance.
* How: Communication between AI and smart cars would allow for a cohesive solution to user error and lead to safer driving. 

# Data for the project
* https://www.kaggle.com/meowmeowmeowmeowmeow/gtsrb-german-traffic-sign/
* Who -  A selection of 43 different street signs typically viewed by drivers with varying sample sizes with some numbering in a few hundred and other several thousand samples. Forms the basis of the identifying specific signs when identified. Minimal external inputs as the data is cropped.
* What - Still images, cropped, real world examples.
* When - In varying weather conditions, lighting, and time of day. Age of the data set based on the web page was last updated two years ago, potentially 2019 but references a competition from 2011.
* Where - Varying places in Germany photographed from clear positions likely from street level or sidewalk.
* Why - Images were collected for the International Joint Conference on Neural Networks and is made available for all to practice on.
* Preprocessing features - Resizing all images to 30 X 30, grayscaling, normalizing, and adding general noise in the model.
* Target - The targets are the labels of the images which have been processed with one-hot encoding for use in the model.  

# Working screens of the project  
![](https://github.com/Cbmunns/Traffic_Sign_Recognition/blob/master/Screenshots/Final%20Submission/Meta%20images.PNG) 
![](https://github.com/Cbmunns/Traffic_Sign_Recognition/blob/master/Screenshots/Final%20Submission/Data.PNG)   
![](https://github.com/Cbmunns/Traffic_Sign_Recognition/blob/master/Screenshots/Final%20Submission/Results.PNG)  
![](https://github.com/Cbmunns/Traffic_Sign_Recognition/blob/master/Screenshots/Final%20Submission/right.PNG)  
![](https://github.com/Cbmunns/Traffic_Sign_Recognition/blob/master/Screenshots/Final%20Submission/stop.PNG)  

# Improvements

* Preprocessing  
  *  Grayscaling
  *  Normalization
* Visualizations 
  *  View images
  *  Data distributions
* Explanation  
  *  Breaking down the model and its components
  *  Tinker with individual componenets
* Modularity  
  *  Save a successful model
  *  Run predictions on individual images
* Results - Increased model accuracy from 93.5% to ~97%

# Important code snippits  
![](https://github.com/Cbmunns/Traffic_Sign_Recognition/blob/master/Screenshots/Final%20Submission/Grayscale.PNG)  
![](https://github.com/Cbmunns/Traffic_Sign_Recognition/blob/master/Screenshots/Final%20Submission/normalization.PNG)  
![](https://github.com/Cbmunns/Traffic_Sign_Recognition/blob/master/Screenshots/Final%20Submission/Testing%20vs%20Training.PNG)  
![](https://github.com/Cbmunns/Traffic_Sign_Recognition/blob/master/Screenshots/Final%20Submission/Model%201.PNG)  
![](https://github.com/Cbmunns/Traffic_Sign_Recognition/blob/master/Screenshots/Final%20Submission/Model%201.PNG)  
 
# Work Sharing 
* Chris Munns - Research, Coding, Testing
* Elizabeth Nastoff - Research, Testing, Powerpoint presentation
* Ashish Sharma -  Preprocessing, report documentation, code review
# Issues / Blockages
* At this time we don’t have the resources to integrate our design into a car so our use case for the self driving car is conceptual.
* There were some problems trying to convert the dataset into grayscale, the images had a green appearance when converted.\
# Github Link
https://github.com/Cbmunns/Traffic_Sign_Recognition  
# Video link  
https://drive.google.com/file/d/1D2BddJbnuqa2qZvM8tZta_w-uyN1julf/view?usp=sharing   
# Presentation slides  
https://docs.google.com/presentation/d/1QZ9vANZer1VsEo5jipuyhZ7oU9eCllO0Tyu4rSdc3VQ/edit?usp=sharing    

# References
https://data-flair.training/blogs/python-project-traffic-signs-recognition/  

https://www.kaggle.com/meowmeowmeowmeowmeow/gtsrb-german-traffic-sign/  

https://git-disl.github.io/GTDLBench/datasets/lisa_traffic_sign_dataset/  

https://towardsdatascience.com/recognizing-traffic-signs-with-over-98-accuracy-using-deep-learning-86737aedc2ab  

https://keras.io/api/