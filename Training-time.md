Models have been developed using a 2 GPU machine (2 Nvidia P100, 16 GB each).

For the model using images 512x512, packed in TFRecord files, the time for one epoch is **691 sec**.

I have used:
* 25 epochs,
* CV with 5 folds

It means about **24 hours** for training.

Currently (23/08/2020) I'm not able to run on TPUs because the model use TF 2.3, which is not yet supported by Kaggle.
