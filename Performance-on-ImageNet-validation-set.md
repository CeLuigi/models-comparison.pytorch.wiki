### Accuracy on validation set (single model)

Results were obtained using (center cropped) images of the same size.

Model | Version | Acc@1 | Acc@5
--- | --- | --- | ---
NASNet-A-Large | [Tensorflow](https://github.com/tensorflow/models/tree/master/research/slim) | 82.69 | 96.16
[NASNet-A-Large](https://github.com/CeLuigi/models-comparison.pytorch#nasnet) | Our porting | 82.50 | 95.45
SENet154 | [Caffe](https://github.com/hujie-frank/SENet) | 81.32 | 95.53
[SENet154](https://github.com/CeLuigi/models-comparison.pytorch#senet) | Our porting | 81.32 | 95.45
InceptionResNetV2 | [Tensorflow](https://github.com/tensorflow/models/tree/master/slim) | 80.40 | 95.30
InceptionV4 | [Tensorflow](https://github.com/tensorflow/models/tree/master/slim) | 80.20 | 95.30
[SE-ResNeXt101_32x4d](https://github.com/CeLuigi/models-comparison.pytorch#senet) | Our porting | 80.236 | 95.028
SE-ResNeXt101_32x4d | [Caffe](https://github.com/hujie-frank/SENet) | 80.19 | 95.04
[InceptionResNetV2](https://github.com/CeLuigi/models-comparison.pytorch#inception) | Our porting | 80.170 | 95.234
[InceptionV4](https://github.com/CeLuigi/models-comparison.pytorch#inception) | Our porting | 80.062 | 94.926
[DualPathNet107_5k](https://github.com/CeLuigi/models-comparison.pytorch#dualpathnetworks) | Our porting | 79.746 | 94.684
ResNeXt101_64x4d | [Torch7](https://github.com/facebookresearch/ResNeXt) | 79.6 | 94.7
[DualPathNet131](https://github.com/CeLuigi/models-comparison.pytorch#dualpathnetworks) | Our porting | 79.432 | 94.574
[DualPathNet92_5k](https://github.com/CeLuigi/models-comparison.pytorch#dualpathnetworks) | Our porting | 79.400 | 94.620
[DualPathNet98](https://github.com/CeLuigi/models-comparison.pytorch#dualpathnetworks) | Our porting | 79.224 | 94.488
[SE-ResNeXt50_32x4d](https://github.com/CeLuigi/models-comparison.pytorch#senet) | Our porting | 79.076 | 94.434
SE-ResNeXt50_32x4d | [Caffe](https://github.com/hujie-frank/SENet) | 79.03 | 94.46
[Xception](https://github.com/CeLuigi/models-comparison.pytorch#xception) | [Keras](https://github.com/keras-team/keras/blob/master/keras/applications/xception.py) | 79.000 | 94.500
[ResNeXt101_64x4d](https://github.com/CeLuigi/models-comparison.pytorch#resnext) | Our porting | 78.956 | 94.252
[Xception](https://github.com/CeLuigi/models-comparison.pytorch#xception) | Our porting | 78.888 | 94.292
ResNeXt101_32x4d | [Torch7](https://github.com/facebookresearch/ResNeXt) | 78.8 | 94.4
SE-ResNet152 | [Caffe](https://github.com/hujie-frank/SENet) | 78.66 | 94.46
[SE-ResNet152](https://github.com/CeLuigi/models-comparison.pytorch/wiki/SENet*-models) | Our porting | 78.64 | 94.39
[SE-ResNet101](https://github.com/CeLuigi/models-comparison.pytorch/wiki/SENet*-models) | Our porting | 78.42 | 94.17
[SE-ResNet101](https://github.com/CeLuigi/models-comparison.pytorch/wiki/SENet*-models) | [Caffe](https://github.com/hujie-frank/SENet) | 78.25 | 94.28
[ResNet152](https://github.com/CeLuigi/models-comparison.pytorch/wiki/TorchVision-models#resnet) | [Pytorch](https://github.com/pytorch/vision#models) | 78.25 | 93.98
[ResNeXt101_32x4d](https://github.com/CeLuigi/models-comparison.pytorch/wiki/ResNeXt*-models) | Our porting | 78.22 | 93.94
[FBResNet152](https://github.com/CeLuigi/models-comparison.pytorch/wiki/Other-models#facebook-resnet) | [Torch7](https://github.com/facebook/fb.resnet.torch) | 77.84 | 93.84
[SE-ResNet50](https://github.com/CeLuigi/models-comparison.pytorch/wiki/SENet*-models) | [Caffe](https://github.com/hujie-frank/SENet) | 77.63 | 93.64
[SE-ResNet50](https://github.com/CeLuigi/models-comparison.pytorch/wiki/SENet*-models) | Our porting | 77.61 | 93.80
[InceptionV3](https://github.com/CeLuigi/models-comparison.pytorch/wiki/Inception*-models#inception-v3) | [Pytorch](https://github.com/pytorch/vision#models) | 77.50 | 93.59
[FBResNet152](https://github.com/CeLuigi/models-comparison.pytorch/wiki/Other-models#facebook-resnet) | Our porting | 77.44 | 93.54
[ResNet101](https://github.com/CeLuigi/models-comparison.pytorch/wiki/TorchVision-models#resnet) | [Pytorch](https://github.com/pytorch/vision#models) | 77.31 | 93.56
[DenseNet161](https://github.com/CeLuigi/models-comparison.pytorch/wiki/TorchVision-models#densenet) | [Pytorch](https://github.com/pytorch/vision#models) | 77.15 | 93.60
[DenseNet201](https://github.com/CeLuigi/models-comparison.pytorch/wiki/TorchVision-models#densenet) | [Pytorch](https://github.com/pytorch/vision#models) | 76.93 | 93.39
[CaffeResnet101](https://github.com/CeLuigi/models-comparison.pytorch/wiki/Other-models#caffe-resnet) | [Caffe](https://github.com/KaimingHe/deep-residual-networks) | 76.40 | 92.90
[CaffeResnet101](https://github.com/CeLuigi/models-comparison.pytorch/wiki/Other-models#caffe-resnet) | Our porting | 76.11 | 92.70
[ResNet50](https://github.com/CeLuigi/models-comparison.pytorch/wiki/TorchVision-models#resnet) | [Pytorch](https://github.com/pytorch/vision#models) | 76.01 | 92.93
[DualPathNet68](https://github.com/CeLuigi/models-comparison.pytorch/wiki/DPN*-models) | Our porting | 75.95 | 92.78
[DenseNet169](https://github.com/CeLuigi/models-comparison.pytorch/wiki/TorchVision-models#densenet) | [Pytorch](https://github.com/pytorch/vision#models) | 75.63 | 92.81
[DenseNet121](https://github.com/CeLuigi/models-comparison.pytorch/wiki/TorchVision-models#densenet) | [Pytorch](https://github.com/pytorch/vision#models) | 74.47 | 91.97
[VGG19_BN](https://github.com/CeLuigi/models-comparison.pytorch/wiki/TorchVision-models#vgg) | [Pytorch](https://github.com/pytorch/vision#models) | 74.22 | 91.85
NASNet-A-Mobile | [Tensorflow](https://github.com/tensorflow/models/tree/master/research/slim) | 74.00 | 91.60
[NASNet-A-Mobile](https://github.com/CeLuigi/models-comparison.pytorch/wiki/NASNet*-models) | Our porting | 74.10 | 91.78
[BNInception](https://github.com/CeLuigi/models-comparison.pytorch/wiki/BNInception-model) | Our porting | 73.48 | 91.55
[VGG16_BN](https://github.com/CeLuigi/models-comparison.pytorch/wiki/TorchVision-models#vgg) | [Pytorch](https://github.com/pytorch/vision#models) | 73.48 | 91.54
[ResNet34](https://github.com/CeLuigi/models-comparison.pytorch/wiki/TorchVision-models#resnet) | [Pytorch](https://github.com/pytorch/vision#models) | 73.27 | 91.43
[VGG19](https://github.com/CeLuigi/models-comparison.pytorch/wiki/TorchVision-models#vgg) | [Pytorch](https://github.com/pytorch/vision#models) | 72.36 | 90.85
[MobileNet-v2](https://github.com/CeLuigi/models-comparison.pytorch/wiki/MobileNet*-models#mobilenet-v2) | Our porting | 71.81 | 90.41
[VGG16](https://github.com/CeLuigi/models-comparison.pytorch/wiki/TorchVision-models#vgg) | [Pytorch](https://github.com/pytorch/vision#models) | 71.63 | 90.37
[VGG13_BN](https://github.com/CeLuigi/models-comparison.pytorch/wiki/TorchVision-models#vgg) | [Pytorch](https://github.com/pytorch/vision#models) | 71.62 | 90.36
[VGG11_BN](https://github.com/CeLuigi/models-comparison.pytorch/wiki/TorchVision-models#vgg) | [Pytorch](https://github.com/pytorch/vision#models) | 70.41 | 89.72
[VGG13](https://github.com/CeLuigi/models-comparison.pytorch/wiki/TorchVision-models#vgg) | [Pytorch](https://github.com/pytorch/vision#models) | 69.98 | 89.31
[ResNet18](https://github.com/CeLuigi/models-comparison.pytorch/wiki/TorchVision-models#resnet) | [Pytorch](https://github.com/pytorch/vision#models) | 69.64 | 88.98
[MobileNet-v1](https://github.com/CeLuigi/models-comparison.pytorch/wiki/MobileNet*-models#mobilenet-v1) | Our porting | 69.52 | 88.98
[VGG11](https://github.com/CeLuigi/models-comparison.pytorch/wiki/TorchVision-models#vgg) | [Pytorch](https://github.com/pytorch/vision#models) | 68.87 | 88.66
[GoogLeNet](https://github.com/CeLuigi/models-comparison.pytorch/wiki/GoogLeNet-model) | Our porting | 66.45 | 87.52
[SqueezeNet1_1](https://github.com/CeLuigi/models-comparison.pytorch/wiki/TorchVision-models#squeezenet) | [Pytorch](https://github.com/pytorch/vision#models) | 58.18 | 80.51
[SqueezeNet1_0](https://github.com/CeLuigi/models-comparison.pytorch/wiki/TorchVision-models#squeezenet) | [Pytorch](https://github.com/pytorch/vision#models) | 58.00 | 80.49
[Alexnet](https://github.com/CeLuigi/models-comparison.pytorch/wiki/TorchVision-models#alexnet) | [Pytorch](https://github.com/pytorch/vision#models) | 56.62 | 79.06