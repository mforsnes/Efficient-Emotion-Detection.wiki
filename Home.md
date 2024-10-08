This repository is for a facial emotion detection project.  This was developed using the FER-2013 dataset as a proof of concept for taking more typical CNN architectures and scaling them down in parameters with minimal impact on the accuracy of the models.  More typical models used for emotion detection have parameters counts upwards of 25 million, for this project I developed a model with 1.2 million parameters what achieves an accuracy value of within 7% of ResNet while being much more efficient to run.

![image](https://github.com/user-attachments/assets/241cb1ee-4d18-44e1-9d4b-8a9900fca478)

I then bagged the models to create an ensemble of five to run in conjunction to increase the stability of the emotion prediction from the model, as well as increase accuracy to within 5% of ResNet.

The five model ensemble were deployed onto a Raspberry Pi 4.  While running five of these lightweight models on a single core of the RPI processor, an inference speed of 0.063 seconds was achieved--fast enough to run real time inference.

![image](https://github.com/user-attachments/assets/f5949aae-4a06-4809-832c-5fca41b859f2)

In practice, running the main code with these models is very smooth and emotion detection is very quick and accurate.  Facial emotion detection is among the more difficult tasks for computer vision, so this architecture/strategy can be deployed for other tasks as well.

