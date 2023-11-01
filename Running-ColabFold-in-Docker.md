## Prerequisites
- Docker should be installed on your machine.
- NVIDIA GPU drivers and the [NVIDIA Docker toolkit](https://github.com/NVIDIA/nvidia-docker) are required for GPU support.

## Installation and Setup

1. **Pull the Docker Image:**  
   First pull the image from the GitHub container registry:
   ```shell
   sudo docker pull ghcr.io/sokrypton/colabfold:1.5.3-cuda12.2.2
   ```

2. **Set Up Cache Directory:**  
   Create a directory to store the AlphaFold2 weights. This directory, referred to as the cache directory, will be reused to avoid downloading weights each time a job is run.

### Downloading AlphaFold2 Weights

1. **Run Docker Image to Download Weights:**  
   Execute the following command to start the Docker container and download the AlphaFold2 weights into your cache directory:
   ```shell
   docker run --user $(id -u) -ti --rm \
     -v /local/path/to/cache:/cache:rw \
     ghcr.io/sokrypton/colabfold:1.5.3-cuda12.2.2 \
     python -m colabfold.download
   ```
   This command mounts the cache directory to `/cache` for storing the downloaded weights. Weights will be stored in the `/local/path/to/cache` directory on your host machine.

## Running a Prediction Job

Once the weights are downloaded, you can run a prediction job.

1. **Prepare Your Input Data:**  
   Place your input sequence file (e.g., `input_sequence.fasta`) in a directory on your host machine. This directory will be mounted into the Docker container.

2. **Run the Prediction:**  
   Use the command below to run the prediction. The input data should be accessible in the container, and the results will be written to the output directory:
   ```shell
   docker run --user $(id -u) -ti --rm --runtime=nvidia --gpus all \
     -v /local/path/to/cache:/cache:rw \
     -v $(pwd):/work:rw \
     ghcr.io/sokrypton/colabfold:1.5.3-cuda12.2.2 \
     colabfold_batch /work/input_sequence.fasta /work/output
   ```
   - `--runtime=nvidia --gpus all` will enable the Nvidia Docker runtime.
   - Replace `input_sequence.fasta` and `output` with your actual input file and desired output directory name.
   - The results will be available in the `output` directory within your current working directory on your host machine after the job is complete.
