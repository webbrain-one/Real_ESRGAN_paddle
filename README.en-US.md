# Real-ESRGAN: Training Real-World Blind Super-Resolution with Pure Synthetic Data


## Table of Contents

```
1. Introduction
2. Dataset
3. Reproduction Results
4. Getting Started
5. Code Structure
6. Model Information
```

## 1. Introduction
![Real-ESRGAN](https://user-images.githubusercontent.com/52402835/144571624-a29d9a88-d08a-4891-8356-2d9d62798774.jpg)

This project implements the Real-ESRGAN network based on the deep learning framework PaddlePaddle. The Real-ESRGAN network is a Generative Adversarial Network (GAN) consisting of an ESRGAN-based generator and a U-Net-based discriminator, capable of super-resolution reconstruction for complex real-world images.


**Paper:** [Real-ESRGAN: Training Real-World Blind Super-Resolution with Pure Synthetic Data](https://paperswithcode.com/paper/real-esrgan-training-real-world-blind-super)

**Reference Repo:** [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN)

Special thanks to ` Xintao ` for contributing the `Pytorch` code of [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN), which improved the efficiency of reproducing the paper in this repo.


## 2. Dataset

The datasets used for training in this project are ```DF2K``` and ```DF2K_multiscale```, which were generated from [DIV2K](http://data.vision.ee.ethz.ch/cvl/DIV2K/DIV2K_train_HR.zip) and [Flickr2K](https://cv.snu.ac.kr/research/EDSR/Flickr2K.tar). Specifically, ```DF2K``` contains 3,450 high-resolution images, and ```DF2K_multiscale``` contains 13,800 low-resolution images at different scales. We have hosted them on [aistudio](https://aistudio.baidu.com/aistudio/datasetdetail/119372).

## 3. Reproduction Results
Based on the training results from the above datasets, the test results on 3 low-resolution images are as follows:

![test_input1](inputs/00003.png)![test_input2](inputs/0014.jpg)![test_input3](inputs/0030.jpg)

<img src='results/00003_out.png' width = '513px'><img src='results/0014_out.jpg' width = '180px'><img src='results/0030_out.jpg' width = '220px'>

The top row shows the test input images, and the bottom row shows the test output images.

The models and training logs used for the above tests can be downloaded from [Baidu Netdisk](https://pan.baidu.com/s/1mWO8aGCNdpRf8vXJIPjGYg), extraction code: b8tl.

Note: Due to network interruptions during training, the training process was divided into several segments; ```net_g_latest2.pdparams``` is the final weight result.

## 4. Getting Started

### 4.1 Environment Preparation

- Hardware: Tesla V100 GPU
- Framework: PaddlePaddle >= 2.2.0


**Clone this project**
```
# clone this repo
git clone https://github.com/20151001860/Real_ESRGAN_paddle.git
cd Real_ESRGAN_paddle
```
**Install third-party libraries**
```
pip install -r requirements.txt
```

### 4.2 Quick Start

**Training**


To train the `Real-ESRGAN` model, we use the same initial model parameters as the original paper, `ESRGAN_SRx4_DF2KOST_official-ff704c30.pth`, and convert them into Paddle format weights `ESRGAN_SRx4_DF2KOST_official-ff704c30.pdparams` for training.
```
python train.py
```

**Testing**

```
python inference_realesrgan.py
```

## 5. Code Structure

```
├─data                          
├─datasets                         
├─experiments                           
├─inputs       
├─loss
├─models
├─options
├─results
├─utils
│  README.md
│  inference_realesrgan.py                                                           
│  requirements.txt                                       
│  train.py                                     

```

## 6. Model Information
Related Information:

| Information | Description |
| --- | --- |
| Author | Brave Potato is not afraid of difficulties! |
| Date | December 20, 2021 |
| Framework Version | PaddlePaddle==2.2.0 |
| Application Scenario | Super-Resolution Reconstruction |
| Hardware Support | GPU, CPU |
| Online Experience | [notebook](https://aistudio.baidu.com/aistudio/projectdetail/3156903)|
