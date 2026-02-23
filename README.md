## Quantization Comparison Results

| Model | Data | Init | W (bits) | A (bits) | Quant | Opt | Size (bits) | Acc (%) | Time (s) | Hardware |
|-------|------|------|----------|----------|--------|------|-------------|---------|----------|----|
| MLP | MNIST | Scratch | 32 | 32 | Floating-point | SGD | 3,440,640 | 98.63 | 32.53 | GPU |
| MLP | MNIST | Scratch | 1 (Binary) | 32 | Binary | ADMM | 212,992 | 93.82 | 66.93 | GPU |
| CNN | MNIST | Scratch | 32 | 32 | Floating-point | SGD | 13,508,608 | 99.10 | 84.98 | GPU |
| CNN | CIFAR-10 | Scratch | 32 | 32 | Floating-point | SGD | 79,204,352 | 81.74 | 397 | GPU |
| CNN | CIFAR-10 | Scratch | 1 (Binary) | 32 | Binary | ADMM | 9,899,008 | 75.75 | 461 | GPU |
| CNN | CIFAR-10 | Pretrained | 1 (Binary) | 32 | Binary | ADMM | 9,899,008 | 80.54 | 468 | GPU |
| PINV | MNIST | - | 1.58 (Ternary) | 32 | Ternary | PINV | 125,824 | 95.30 | 638.64 | CPU/GPU |
