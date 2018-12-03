# basic unet impelementation by zhixuhao
This unet implementation is based on the code written by [zhixuhao](https://github.com/zhixuhao/unet).

The code was changed in some ways, but the most important change was to add an option to initialize the weights using the compatible vgg16 layers trained on imagenet. Inspiration for this was found [here](https://www.microsoft.com/developerblog/2018/07/05/satellite-images-segmentation-sustainable-farming/).