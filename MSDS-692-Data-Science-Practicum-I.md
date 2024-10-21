## Data Science Practicum I Process

First step was trying to do an image deblur or sharpening from a tutorial to get an idea of the process. I used this tutorial for my initial start. 

[https://github.com/done-n-dusted/deblur-fashionmnist/blob/master/Denoising_v1.ipynb](https://github.com/done-n-dusted/deblur-fashionmnist/blob/master/Denoising_v1.ipynb)

After getting an idea an idea of the process, I wanted to create a neural network that focused on de blurring on a separate image dataset other than fashionmnist. I also decided to use PyTorch as opposed to keras/tensorflow.

For my next iteration, I used this setup as a guide. 

[https://debuggercafe.com/image-deblurring-using-convolutional-neural-networks-and-deep-learning/](https://debuggercafe.com/image-deblurring-using-convolutional-neural-networks-and-deep-learning/)

I used the same image dataset that this guide had. [https://www.kaggle.com/datasets/kwentar/blur-dataset](https://www.kaggle.com/datasets/kwentar/blur-dataset)

The first challenge was to alter the code so that it could be used in a google colab notebook. I used google colab so that I could utilize the cloud GPU that they have. Also it is useful to work online since I can easily switch from my desktop and laptop without having to transfer files or upload to github each time I want to switch. The added bonus of using a notebook is to be able to run code per cell.

The biggest challenge was to find the best hyper parameters to achieve optimal results. In addition, and this is still something I'm working on for the next step, the other challenge was to separate each image according to the batch size. So if the batch size is 3, there would be 3 separate images rather than having them grouped together as an output. 

The next challenge was to get a good metric that can measure how the network did quantitatively. MSELoss was the best choice here since this was basically a regression task rather than a classification task.

Here is the Loss graph (can also be found in the deblur_final notebook).

![image](https://github.com/user-attachments/assets/f01b0391-14ea-47f4-8fe3-27116e6a90a6)

Here is the output of a 3 batch run through.

![image](https://github.com/user-attachments/assets/50172af6-cd66-4e40-8378-e4df47548d27)

The above image shows the first and last epoch (40 epochs).

The next steps for practicum II are as follows:
* Validate model with different image datasets
* Create different models, including use of pre-trained networks
* Compare the models on results and performance
* Possibly deploy an application with the best model with something like Streamlit
