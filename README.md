# Pytorch3d Rasterization to Pointcloud

This repository contains code to rasterize 3D mesh models into multi-view RGB-D images using Pytorch3D, and generate point clouds with color and normal.

## Requirements
Create conda environments:
```
conda create -n pytorch3d python=3.12
conda activate pytorch3d
```

Install packages:
```
pip install -r requirements.txt
```

## Install Pytorch3d
```
pip install "git+https://github.com/facebookresearch/pytorch3d.git@stable" --no-build-isolation
```

## Install PyCuda
```
git clone https://github.com/inducer/pycuda.git /tmp/pycuda
cd /tmp/pycuda
python configure.py --cuda-enable-gl
python setup.py
```

## Usage

```
sh run.sh
```

Parameters in `run.sh` can be modified to fit your needs. Some of the important parameters are:
- `--dataset`: Dataset name, we provide support for ShapeNet and Objaverse
