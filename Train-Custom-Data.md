This guide explains how to train your own **custom dataset** with YOLOv5.

## Before You Start

Clone this repo, download [COCO](http://cocodataset.org/#home) dataset, and install [requirements.txt](https://github.com/ultralytics/yolov5/blob/master/requirements.txt) dependencies, including **Python>=3.7** and **PyTorch>=1.5**.

```bash
git clone https://github.com/ultralytics/yolov5
bash yolov5/data/get_coco2017.sh  # 19GB
cd yolov5
pip install -U -r requirements.txt
```

## Train On Custom Data

TODO: Complete section

## Reproduce Our Environment

To access an up-to-date working environment (with all dependencies including CUDA/CUDNN, Python and PyTorch preinstalled), consider a:

- **GCP** Deep Learning VM with $300 free credit offer: See our [GCP Quickstart Guide](https://github.com/ultralytics/yolov5/wiki/GCP-Quickstart) 
- **Google Colab Notebook** with 12 hours of free GPU time: [Google Colab Notebook](https://github.com/ultralytics/yolov5/blob/master/tutorial.ipynb)
- **Docker Image** from https://hub.docker.com/r/ultralytics/yolov5. See [Docker Quickstart Guide](https://github.com/ultralytics/yolov5/wiki/Docker-Quickstart) 