## Clonning The Project

1. Clone th project using this link: https://github.com/MertUnlu-SWE/SWE599.git  
2. Download the required folders and files from the google drive link: https://drive.google.com/drive/u/0/folders/1TXOyDX2QH4PQ91MaGnseD4JaM2beXNda  
3. Paste the downloaded files to the "Simswap-main" directory  

## Prerequsuites
1. Anaconda
2. Python (3.8)
3. Node.js

## Project Setup

Setup conda:
```bash
conda create -n simswap38 python=3.8
conda activate simswap38
```

Change directory to:
```bash
cd Simswap-main
```
Install requirements:
```bash
pip install -r requirements.txt
```

Run deepfake test (swap single face):
```bash
python test_video_swapsingle.py --isTrain false --name SimSwap_224 --Arc_path arcface_model/arcface_checkpoint.tar --pic_a_path demo_file/pic_a.jpg --video_path demo_file/target_video.mp4 --output_path demo_file/output_video.mp4 --temp_path ./temp_results --use_mask --gpu_ids 0
```

Metrics will be collected and exported under **"logs"** directory and output will be under **"output"** directory.

## Project Folder Structure
```plain text
SimSwap/
├── arcface_model/        # ArcFace model files
├── checkpoints/          # Training checkpoints
├── crop_224/             # Cropped images (224x224)
├── data/                 # Dataset files
├── demo_file/            # Demo files
├── docs/                 # Documentation
├── insightface_func/     # InsightFace functions
├── logs/                 # Log files
├── models/               # Model definitions
├── options/              # Configuration options
├── output/               # Output files
├── parsing_model/        # Parsing model files
├── pg_modules/           # PG modules
├── simswaplogo/          # Logo files
├── temp_results/         # Temporary results
├── util/                 # Utility functions
├── .gitattributes
├── .gitignore
├── LICENSE
├── MultiSpecific.ipynb
├── README.md
├── SimSwap colab.ipynb
├── cog.yaml
├── download-weights.sh
├── predict.py
├── test_one_image.py
├── test_video_swap_multispecific.py
├── test_video_swapmulti.py
├── test_video_swapspecific.py
├── test_wholeimage_swap_multispecific.py
├── test_wholeimage_swapmulti.py
├── test_wholeimage_swapsingle.py
├── test_wholeimage_swapspecific.py
├── test_video_swapsingle.py
├── train.ipynb
└── train.py
```