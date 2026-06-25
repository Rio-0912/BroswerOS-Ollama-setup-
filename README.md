Okwy so setup the browser os i.e perpexity open source 

install ollama 

```bash 
curl -fsSL https://ollama.com/install.sh | sh
```

if you download docker the do thsi 
```
apptainer pull docker://ollama/ollama
```


setup 
``` 
apptainer exec --nv ollama_latest.sif nvidia-smi
```

check if its working or not 
```
curl localhost:11434/api/ps
```

use this to download the the models 
```bash
apptainer exec ollama_latest.sif ollama pull qwen3:32b
```
ouput should be like 
```
pulling manifest
pulling 3291abe70f16: 100% ▕██████████████████████████████████████████████████████████▏  20 GB
pulling ae370d884f10: 100% ▕██████████████████████████████████████████████████████████▏ 1.7 KB
pulling d18a5cc71b84: 100% ▕██████████████████████████████████████████████████████████▏  11 KB
pulling cff3f395ef37: 100% ▕██████████████████████████████████████████████████████████▏  120 B
pulling afdf5c7585b3: 100% ▕██████████████████████████████████████████████████████████▏  488 B
verifying sha256 digest
writing manifest
success
```

download apptainer and run the docker in that 
```
 apptainer run --nv ollama_latest.sif serve
```

```bash
#load the model into the mem
apptainer exec ollama_latest.sif ollama run qwen3:32b
```

Expected model to use
My order for BrowserOS
1. qwen3:32b ⭐⭐⭐⭐⭐
2. kimi-k2 ⭐⭐⭐⭐⭐
3. gpt-oss:120b ⭐⭐⭐⭐⭐
4. deepseek-r1:70b ⭐⭐⭐⭐½
5. llama3.1:70b ⭐⭐⭐⭐
6. qwen2.5vl:72b ⭐⭐

connect with your ec2 instance - cloud provider - gpu server etc 
``` ssh -L 11434:localhost:11434 username@<your-ip> -p <port> ```
