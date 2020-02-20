Once you have added a meaningful number of (extra) examples, you can do a (new) training run. The number of added examples that is meaningful will depend on the case, but could be any number between 10 and 50 (or more).

Once the result is good enough, it can be interesting to do a run on the entire territory.

You start any run by configuring the tasks you want to run in the tasks.csv file in the directory where your projects are located. Every task has the following properties:
* **active**: if 1, the task will be executed when you run orthoseg
* **config**: path to the config file to use for this task. If it is a relative path, it is treated as relative to the location of the tasks.csv file.
* **action**: the action to run. The following actions are supported:
  * **load_images**: preload the images from prediction image layer (can be specified using the predict.image_layer parameter) to the image dir (parameter dirs.base_image_dir). The predict action will segment all (and only) images that are preloaded this way.
  * **load_images_sample**: preload a sample of the images from the prediction image layer (parameter predict.image_layer) to the image dir (parameter dirs.base_image_dir). The train action will, after training the neural network, segment all images that are preloaded this way so you can evaluate the performance of the segmentation on this sample set.
  * **train**: 
    * If the input label files have changed since the last run, the next traindata_id is determined (= last traindata_id + 1) and the train, validation and (optional) test images are generated using the image layer (-> WMS server) provided for the label file. Corresponding masks are generated as well. 
    * Then it will start learning the neural network... till the accuracy stops improving.
    * Next, the best network trained will be used to run a prediction on the following directories:
      1. the train images ({project_dir}/training/{traindata_id}/train")
      1. the validation images ({project_dir}/training/{traindata_id}/validation")
      1. the test images ({project_dir}/training/{traindata_id}/test")
      1. random test images, if/as defined in the configuration
  * **predict**: use the most recent trained network available to segment the images available in the image cache for the image layer specified in parameter predict.layer
  * **postprocess**: postprocess the data created in the predict step:
    1. vectorize the result
    1. apply a union (dissolve) on all the data (only if the victorized result < 1 GB at the moment, otherwise too slow)
    1. apply a simplify

Now the tasks are configured, run the following script to execute all active tasks:

`orthoseg.py -t {filepath_of_tasks_file}`

> **Remark:**
> Because tasks often take quite a while, orthoseg maximally tries to resume work that was started but was not finished yet. Eg. when predicting a large area, OrthoSeg will save the prediction per image, so if the prediction process is stopped for any reason and restarted, it will continue where it stopped.
