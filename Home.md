I used a fully connected neural Network to upgrade the accuracy of my gesture recognition model, using trial and error (due to lack of computing power ) I determined that around 60 is a good number of functions to have, I did try to use different epoch sizes in training the best model, and I found that 200 epochs was the best, I Have uploaded a 200 epoch pre-trained model, the figures below tell the story

Training and validation sets were separated using Scikit-learn's train test split, the test set was 30% of the total data, validation was 30% of the training set.

**100-Epoch**
![100 epoch](https://github.com/johnmisquita/Gesture-recognition-contd-using_a_fully_connected_neural_network/blob/master/Training%20_loss_training_accuracy_100_epoch.png?raw=true)
![100 epoch](https://github.com/johnmisquita/Gesture-recognition-contd-using_a_fully_connected_neural_network/blob/master/Validation_loss_Validation_Acc_100_epoch.png?raw=true)

**200-Epoch**

![200-epoch](https://github.com/johnmisquita/Gesture-recognition-contd-using_a_fully_connected_neural_network/blob/master/Training_loss_training_accc_200_epoch.png?raw=true)

![200-epoch](https://github.com/johnmisquita/Gesture-recognition-contd-using_a_fully_connected_neural_network/blob/master/validation_loss_validation_acc_200_epoch.png?raw=true)

**300-Epoch**

![300-Epoch](https://github.com/johnmisquita/Gesture-recognition-contd-using_a_fully_connected_neural_network/blob/master/Train_loss_train_acc_300_epoch.png?raw=true)

![300-epoch](https://github.com/johnmisquita/Gesture-recognition-contd-using_a_fully_connected_neural_network/blob/master/validation_loss_validation_Acc_300_epoch.png?raw=true)

**400-Epoch**

![400-Epoch](https://github.com/johnmisquita/Gesture-recognition-contd-using_a_fully_connected_neural_network/blob/master/Train_loss_train_acc_epoch_400.png?raw=true)

![400-Epoch](https://github.com/johnmisquita/Gesture-recognition-contd-using_a_fully_connected_neural_network/blob/master/Validation_loss_validation_acc_epoch_400.png?raw=true)

**500-Epoch**

![500-Epoch](https://github.com/johnmisquita/Gesture-recognition-contd-using_a_fully_connected_neural_network/blob/master/Train_loss_train_acc_epoch_500.png?raw=true)

![500-Epoch](https://github.com/johnmisquita/Gesture-recognition-contd-using_a_fully_connected_neural_network/blob/master/validation_loss_validation_acc_epoch_500.png?raw=true)

**Test accuracy of all epochs combined**

![test_Accuracy_of_all_epochs](https://github.com/johnmisquita/Gesture-recognition-contd-using_a_fully_connected_neural_network/blob/master/Test_acc_and_Test_loss.png?raw=true)
