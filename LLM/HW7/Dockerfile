FROM pytorch/pytorch:2.8.0-cuda12.8-cudnn9-runtime@sha256:417bd75df6365104c283ea4c1651fb3530d9eb5a4c2fafa51943cff2a94e6385
RUN pip install --no-cache-dir transformers==4.55.2 datasets==4.1.1 \
    accelerate==1.10.1 llmcompressor==0.8.1 compressed-tensors==0.12.2 \
    numpy==2.2.6 pandas==2.2.3 safetensors==0.8.0 huggingface-hub==0.36.2 pyarrow==26.0.1 pydantic==2.14.4 \
    tqdm nbclient==0.10.2 nbformat==5.10.4 ipykernel==6.30.1 matplotlib==3.10.7
ENV TOKENIZERS_PARALLELISM=false TORCHINDUCTOR_COMPILE_THREADS=4
WORKDIR /homework
