Once you have add a meaningful number of (extra) examples, you can do a (new) training run. The number of added examples that is meaningful will depend on the case, but could be any number between 10 and 50 (or more of course).

You start a training run by running the script ``run_{segment_subject}.py

This script will:
1. If the input label files have changed since the last run, the next traindata_id is determined (= last traindata_id + 1) and the train, validation and (optional) test images are generated using the image layer (-> WMS server) provided. Corresponding masks are generated as well. 
1. Then it will start learning the neural network... till it stops to improve.
1. Next, the best network trained will be used to run a prediction on the following directories:
   * the train images ({project_dir}/training/{traindata_id}/train")
   * the validation images ({project_dir}/training/{traindata_id}/validation")
   * the test images ({project_dir}/training/{traindata_id}/test")
   * random test images, if/as defined in the configuration
