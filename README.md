# ECE 4990 Final Project
This project is forked from and based on:
> ## Multi-Sensor Object Anomaly Detection: Unifying Appearance, Geometry, and Internal Properties [[GitHub Repo](https://github.com/MapleBoat/MulSen-AD)] [[Project Page](https://mapleboat.github.io/MulSen_AD/index.html)] [[ArXiv](https://arxiv.org/abs/2412.14592)] [[Dataset](https://huggingface.co/datasets/orgjy314159/MulSen_AD/tree/main)]
> 
> ## Table of Contents
> - Abstract
> - Mulsen-AD Dataset
>   - Collection Pipeline
>   - Object Categories
>   - Anomaly Types
>   - Data Directory
> - Download
>   - Dataset
>   - Checkpoint
> - Getting Started in the MulSen-AD Setup
>   - Installation
>   - Train and Test
> - Mulsen AD Benchmark
> - To use our dataset for Single 3D Anomaly Detection
> - Single 3D Benchmark
> - Single Image/Infrared Benchmark
> 
> ## 1. Abstract
>Object anomaly detection is essential for industrial quality inspection, yet traditional single-sensor methods face critical limitations. They fail to capture the wide range of anomaly types, as single sensors are often constrained to either external appearance, geometric structure, or internal properties. To overcome these challenges, we introduce **MulSen-AD**, the first high-resolution, multi-sensor anomaly detection dataset tailored for industrial applications. MulSen-AD unifies data from **RGB cameras, laser scanners, and lock-in infrared thermography**, effectively capturing external appearance, geometric deformations, and internal defects. The dataset spans 15 industrial products with diverse, real-world anomalies. This project presents MulSen-AD Bench, a benchmark designed to evaluate multi-sensor methods, and proposes MulSen-TripleAD, a decision-level fusion algorithm that integrates these three modalities for robust, unsupervised object anomaly detection. Experiments demonstrate that multi-sensor fusion substantially outperforms single-sensor approaches, achieving 96.1\% AUROC in object-level detection accuracy. These results highlight the importance of integrating multi-sensor data for comprehensive industrial anomaly detection. 
> 
> 
> 
> ## 2. MulSen-AD Dataset
> 
> ### 2.1 Collection Pipeline
> MulSen-AD includes **infrared images** (gray-scale images) by lock-in infrared thermography, **RGB images** acquired by cameras and **high-resolution 3D point clouds** by laser scanners. The following figure shows the data collection pipeline, the pink ’Piggy’ object serves as the example for data collection.
> 
> ![piplien](./img/device.png)
> 
> ### 2.2 Object Categories
> The MulSen-AD dataset includes a collection of 15 objects which are constructed out of different materials, including metal, plastic, fiber, rubber, semiconductor and composite materials, with different shapes, sizes, and colors. The collection includes 'button cell', 'capsule', 'cotton', 'cube', 'flat pad', 'light', 'nut', 'piggy', 'plastic cylinder', 'screen', 'screw', 'solar panel', 'spring pad', 'toothbrush', and 'zipper'.
> 
> ![piplien](./img/cases.png)
> 
> ### 2.3 Anomaly Types
> The objects were manually altered to have a total 14 types of anomalies and were labeled/categorized accordingly.  Anomaly types include 'crack', 'hole', 'squeeze', 'broken', 'broken inside', 'broken outside', 'crease', 'scratch', 'foreign body', 'label', 'bent', 'color', 'open', 'substandard', and 'detachment inside'. The anomalies were designed to simulate real industrial situations, with a wide distribution of types, including **surface, internal, and 3D geometric anomalies**. 
> 
> <!-- Capsule： -->
> 
> ![Capsule](./img/Capsule.jpg)
> 
> <!-- Light： -->
> 
> ![Light](./img/Cotton.jpg)
> 
> <!-- Cotton： -->
> 
> ![Light](./img/Cube.jpg)
> 
> ![Light](./img/Piggy.jpg)
> 
> *More samples can be found on the [website](https://mapleboat.github.io/MulSen_AD/index.html).
> 
> ### 2.4 Data Directory
> 
> - **Note:** Object-level labels are stored in the `RGB/GT/[anomaly_type]/data.csv` file, where `[anomaly_type]` should be replaced with the actual exception type.
> ```
> MulSen_AD.rar
> ├── capsule                              ---Object class folder.
>     ├── RGB                              ---RGB images
>         ├── train                        ---Training dataset of RGB images of object, such as capsule
>             ├── 0.png
>             ...
>         ├── test                         ---Testing dataset of RGB images of object, such as capsule
>             ├── hole                     ---Type of anomaly, such as hole. 
>                 ├── 0.png
>                 ...
>             ├── crack                    ---Type of anomaly, such as crack.
>                 ├── 0.png
>                 ...
>             ├── good                     ---RGB images of object, such as capsule, without anomalies.
>                 ├── 0.png
>                 ...
>             ...
>         ├── GT                           ---Ground truth segmentation mask for anomaly's location on object
>             ├── hole
>                 ├── 0.png
>                 ├── data.csv             ---Label information (0 = no GT available for sensor type, 1 = GT is available)
>                 ...
>             ├── crack
>                 ├── 0.png
>                 ├── data.csv
>                 ...
>             ├── good
>                 ├── data.csv
>             ...
>         ...
>     ├── Infrared                        ---Infrared images of object, such as capsule
>         ├── train
>         ├── test
>         ├── GT
>     ├── Pointcloud                      ---Point cloud maps of object, such as capsule
>         ├── train
>         ├── test
>         ├── GT
>             ├── hole
>                 ├── 0.txt              ---3D coordinates of anomalous region on object's point cloud map
> ├── cotton                             ---Object class folder.                      
>     ... 
> ...
> ```
> 
> 
> 
> ## 3. Download
> 
> ### 3.1 Dataset
> 
> 
> Download [MulSen_AD.rar](https://huggingface.co/datasets/orgjy314159/MulSen_AD/tree/main) and extract into `./datasets/MulSen_AD`
> 
> ### 3.2 Checkpoint
> 
> To download the pre-trained PointMAE model using [this link](https://drive.google.com/file/d/1-wlRIz0GM8o6BuPTJz4kTt6c_z1Gh6LX/view?usp=sharing). 
> 
> After download, put the checkpoint file in `./checkpoints` folder.
> 
> 
> 
The above blockquote was the work of the original MulSen-AD authors. If the above download links have become inaccessible, try finding and downloading `MulSen_AD.rar` and `pointmae_pretrain.pth` from [here](https://drive.google.com/drive/folders/1A4GqMSu4bosp4gOvM9dHbBqc6G5XGnNI?usp=sharing). That link also archives the pretrained weights for some timm models if you want them to load from offline rather than from online, but they are unnecessary and will require changes to `models.py` code to use. Ensure that the dataset and checkpoint file are set up as described from above, then, follow the setup instructions below for running our project:

## 4. Getting Started
Requirements:
- NVIDIA GPU
  - Our project ran on two Windows computers: one had RTX 3060 and the other had GTX 1050
- If using Windows, install Microsoft Visual Studio's C++ build tools and MSVC compiler
  - Our project used [Visual Studio 2019 Community](https://aka.ms/vs/16/release/vs_community.exe), specifically the workload for "Desktop development with C++" and its included components
  - Add locations of `cl.exe` and `cmake.exe` to `PATH` in system's environment variables
- Install a version of [NVIDIA CUDA Toolkit](https://developer.nvidia.com/cuda-toolkit-archive) that is compatible with system's GPU (check [here](https://en.wikipedia.org/wiki/CUDA#GPUs_supported) to find compatible versions) and add location of `nvcc.exe` to system environment's `PATH`
  - Our project used [CUDA Toolkit 11.3](https://developer.nvidia.com/cuda-11.3.0-download-archive?target_os=Windows&target_arch=x86_64&target_version=10&target_type=exe_local)
- Install conda through Anaconda or Miniconda from [here](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html)
- The installation files for the applications we used (Visual Studio 2019 Community, CUDA Toolkit 11.3, Anaconda) have been stored in [here](https://drive.google.com/drive/folders/1A4GqMSu4bosp4gOvM9dHbBqc6G5XGnNI?usp=sharing) if they become inaccessible online.

### 4.1 Setup
Use Anaconda Prompt, Windows Command Prompt, or a similar application to type commands.
Create an environment using conda:
```
conda create -n MulSen_AD python=3.8
conda activate MulSen_AD
conda install git
```

Clone the repository:
```
git clone https://github.com/EdwinEstrada102/MulSen-AD.git
cd MulSen-AD
```  
Since our project used CUDA 11.3, the contents of `requirements1.txt` has `cu113` included in the top line's URL and lines for the `torch` and `torchvision` packages which indicates built-in CUDA support for these PyTorch packages. If you have an older GPU that isn't compatible with 11.3, your system might not be capable of running this project. If you have a newer GPU that is incompatible with 11.3, you must change the text to package versions of `torch`, `torchvision`, and built-in CUDA that are compatible each other and your system. After any necessary changes, save the text files.

Install dependencies:
```
pip install -r requirements1.txt
pip install -r requirements2.txt
```  

### 4.2 Train and Test
Ensure that the dataset and checkpoints have been downloaded and placed in the corresponding folders. The file format is like this:
```
MulSen-AD
 └ checkpoints
    └ pointmae_pretrain.pth
 └ datasets
    └ MulSen_AD
       └...
 └...
```


Train and test with the following command:
```
python Test.py --method_name PC+RGB+Infra+gating --rgb_backbone_name vit_base_patch8_224.dino --dataset_path ./datasets/MulSen_AD --output_dir ./output_dir
```
Refer to start.sh file for other possible commands including the different feature extractor models we used (vit_base_patch8_224_in21k, vit_base_patch14_dinov2.lvd142m, vit_base_patch16_224.dino, vit_small_patch8_224.dino).

The below blockquote is a continuation of the original MulSen-AD authors' contribution:
> 
> ## 5 Mulsen-AD Benchmark
> Due to space limit, detailed Mulsen-AD bench can refer to Tab4&Tab5 in our [[Paper](https://arxiv.org/abs/2412.14592)]
> ## 6 To use our dataset for Single 3D Anomaly Detection
> - Our Mulsen-AD dataset contains a high quality 3D dataset. We also encourage to just use our dataset for 3D anomaly detection.
> 
> - **Note:** In the MulSen-AD setting, an object is labeled as abnormal if any one of the three modalities (RGB images, infrared images, or point clouds) is labeled as abnormal. However, in the single 3D AD setting, an object is labeled as abnormal only if the point cloud specifically is labeled as abnormal. (You could refer to the csv label file in our dataset). 
> 
> For convenience, you can directly download our dataset along with the following class code for 3D anomaly detection. The benchmark details are provided in Section 10 (Single 3D Benchmark) of the supplementary material above.
> 
> **Single 3D Train/Test Dataset Class: `./dataset_3D.py`**
> ## 7 Single 3D Benchmark
> Due to space limit, detailed Single-3D-AD bench can refer to Tab8&Tab9 in our [[Supplementary](https://arxiv.org/abs/2412.14592)]
> ## 8 Single Image/Infrared Benchmark
> Refer to ## 7 Single 3D Benchmark and modify `./dataset_3D.py`**
> 
> ## Thanks
> 
> Our code is built on [PatchCore](https://github.com/amazon-science/patchcore-inspection), [Real3D-AD](https://github.com/eliahuhorwitz/3D-ADS) and [M3DM](https://github.com/nomewang/M3DM), thanks for their excellent works!
> 
> ## Citation
> Please cite the following paper if this work helps your project:
> ```bibtex
> @article{li2024multi,
>   title={Multi-Sensor Object Anomaly Detection: Unifying Appearance, Geometry, and Internal Properties},
>   author={Li, Wenqiao and Zheng, Bozhong and Xu, Xiaohao and Gan, Jinye and Lu, Fading and Li, Xiang and Ni, Na and Tian, Zheng and Huang, Xiaonan and Gao, Shenghua and others},
>   journal={arXiv preprint arXiv:2412.14592},
>   year={2024}
> }
> ```
> 
> ## License
> ```
> MIT License
> 
> Copyright (c) 2025 Mulsen-AD
> 
> Permission is hereby granted, free of charge, to any person obtaining a copy
> of this software and associated documentation files (the "Software"), to deal
> in the Software without restriction, including without limitation the rights
> to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
> copies of the Software, and to permit persons to whom the Software is
> furnished to do so, subject to the following conditions:
> 
> The above copyright notice and this permission notice shall be included in all
> copies or substantial portions of the Software.
> 
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
> IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
> FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
> AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
> LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
> OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
> SOFTWARE.
> ```
>
## We thank the MulSen-AD authors for their work.
