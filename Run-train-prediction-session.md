Once you have add a meaningful number of (extra) examples, you can do a (new) training run. The number of added examples that is meaningful will depend on the case, but could be any number between 10 and 50 (or more of course).

You start a training run by configuring the tasks you want to run in the tasks.csv file in the directory where your projects are located. All tasks thats where the column "active" is 1 will be executed when you run the script
  
  `orthoseg.py -t {filepath_of_tasks_file}`

The tasks that are available are the following:
1. **load_images**: 
1. **load_images_sample**: 
1. **train**: 
   1. If the input label files have changed since the last run, the next traindata_id is determined (= last traindata_id + 1) and the train, validation and (optional) test images are generated using the image layer (-> WMS server) provided for the label file. Corresponding masks are generated as well. 
   1. Then it will start learning the neural network... till the accuracy stops improving.
   1. Next, the best network trained will be used to run a prediction on the following directories:
      * the train images ({project_dir}/training/{traindata_id}/train")
      * the validation images ({project_dir}/training/{traindata_id}/validation")
      * the test images ({project_dir}/training/{traindata_id}/test")
      * random test images, if/as defined in the configuration
1. **predict**: use the most recent trained network available to segment the images available in the image cache for the predict.layer
1. **postprocess**: postprocess the data created in the predict step:
   1. vectorize the result
   1. apply a union on all the data (if the victorized result < 1 GB at the moment, otherwise too slow)
   1. apply a simplify
