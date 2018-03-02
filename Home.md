I used a fully connected neural Netwrok to upgrade the accuracy of my gesture recognition model, using trial and error (due to lack of computing power ) I determined that around 60 is a good number of functions to have, I did try to use different epoch sizes in training the best model, and I found that 200 epochs was the best, I Have uploaded a 200 epoch per-trained model, the figures tell the story

Training and validation sets were separated using scikit-learn's train test split, test set was 30% of the total data , validation was 30% of the training set.

**100-Epoch**
![100 epoch](https://github.com/johnmisquita/Gesture-recognition-contd-using_a_fully_connected_neural_network/blob/master/Training%20_loss_training_accuracy_100_epoch.png?raw=true)
![100 epoch](https://github.com/johnmisquita/Gesture-recognition-contd-using_a_fully_connected_neural_network/blob/master/Validation_loss_Validation_Acc_100_epoch.png?raw=true)

**200-Epoch**