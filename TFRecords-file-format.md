After having downloaded images from Kaggle site, I have preprocessed images (for example resizing all images to the same size) and I have packed the images in several files in **TFRecords** format.

This way, data loading during training is very fast and I have been able to keep GPU usage above 85%.

I have produced two kinds of files: train and test (starting from train and test dataset).
Train files contain labeled images.
Test files contain un-labeled images.

This is the format of train files records:

`feature = {`
      `'image': _bytes_feature(img),`
      `'patient_id': _int64_feature(patient_id),`
      `'side': _int64_feature(side),       # 0,1, left,right`
      `'label': _int64_feature(label) # [0, 4]`
  `}`

where side is 0, 1 (0 = left, 1 = right side).

label is an integer in [0,1,2,3,4], where each value corresponds to a different class 

`0 - No DR`

`1 - Mild`

`2 - Moderate`

`3 - Severe`

`4 - Proliferative DR`

(see Kaggle documentation).

One example on how to train a model using TFRecord file can be found here: https://keras.io/examples/keras_recipes/tfrecord/
