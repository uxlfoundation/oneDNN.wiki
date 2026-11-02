# AArch64 Testing Status

## Unit test results

### c6g

:white_check_mark: unit tests passed

### c7g

:white_check_mark: unit tests passed

### c8g

:white_check_mark: unit tests passed

## Performance test results

### c7g

| problem | oneDNN (v3.12) time(ms) | oneDNN (ddbe7c) time(ms) | speedup (>1 is faster) |
| :---: | :---: | :---: | :---:|
|<details><summary>matmul dt=s8:s8:f32 bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 --bia-dt=f32 112x2048:2048x1000-n"resnet:ip1*1"</details>|0.236|0.214|$${\color{green}1.11\times}$$|
|<details><summary>matmul dt=s8:s8:f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 112x2048:2048x1000-n"resnet:ip1*1"</details>|0.235|0.213|$${\color{green}1.1\times}$$|
|<details><summary>matmul dt=s8:s8:f32 bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 --bia-dt=f32 64x2048:2048x1000-n"resnet-sparse:ip1*1"</details>|0.201|0.179|$${\color{green}1.12\times}$$|
|<details><summary>matmul dt=s8:s8:f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 64x2048:2048x1000-n"resnet-sparse:ip1*1"</details>|0.2|0.179|$${\color{green}1.12\times}$$|
|<details><summary>matmul</summary>--mode=P --max-ms-per-prb=300 --matmul 12x128x64:12x64x128-n"encoder:QK-matmul:12"</details>|0.0378|0.0322|$${\color{green}1.17\times}$$|
|<details><summary>matmul dt=s8:s8:f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 12x128x64:12x64x128-n"encoder:QK-matmul:12"</details>|0.0107|0.00952|$${\color{green}1.13\times}$$|
|<details><summary>matmul</summary>--mode=P --max-ms-per-prb=300 --matmul 12x128x128:12x128x64-n"encoder:WV-matmul:12"</details>|0.0347|0.0295|$${\color{green}1.17\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --attr-fpmath=bf16 112x2048:2048x1000-n"resnet:ip1*1"</details>|0.501|0.224|$${\color{green}2.23\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --attr-fpmath=bf16 64x2048:2048x1000-n"resnet-sparse:ip1*1"</details>|0.29|0.129|$${\color{green}2.25\times}$$|
|<details><summary>matmul</summary>--mode=P --max-ms-per-prb=300 --matmul --attr-fpmath=bf16 12x128x64:12x64x128-n"encoder:QK-matmul:12"</details>|0.0186|0.0134|$${\color{green}1.38\times}$$|
|<details><summary>matmul</summary>--mode=P --max-ms-per-prb=300 --matmul --attr-fpmath=bf16 12x128x128:12x128x64-n"encoder:WV-matmul:12"</details>|0.0197|0.0142|$${\color{green}1.39\times}$$|
|<details><summary>matmul dt=f16:f16:f16</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=f16:f16:f16 12x128x64:12x64x128-n"encoder:QK-matmul:12"</details>|0.0363|0.031|$${\color{green}1.17\times}$$|
|<details><summary>matmul dt=f16:f16:f16</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=f16:f16:f16 12x128x128:12x128x64-n"encoder:WV-matmul:12"</details>|0.0352|0.03|$${\color{green}1.17\times}$$|
|<details><summary>eltwise alg=gelu-erf</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=gelu-erf --alpha=0 --beta=0 1536x384</details>|0.0608|0.0332|$${\color{green}1.83\times}$$|
|<details><summary>eltwise dt=bf16 alg=gelu-erf</summary>--mode=P --max-ms-per-prb=300 --eltwise --dt=bf16 --alg=gelu-erf --alpha=0 --beta=0 1536x384</details>|0.0645|0.0198|$${\color{green}3.26\times}$$|
|<details><summary>eltwise alg=gelu-erf</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=gelu-erf --alpha=0 --beta=0 384x384</details>|0.0166|0.00977|$${\color{green}1.7\times}$$|
|<details><summary>eltwise alg=relu-dst</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=relu-dst --alpha=0 --beta=0 384x384</details>|0.00269|0.00244|$${\color{green}1.1\times}$$|
|<details><summary>eltwise alg=gelu-erf</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=gelu-erf --alpha=0 --beta=0 384x384</details>|0.0166|0.00977|$${\color{green}1.7\times}$$|
|<details><summary>eltwise alg=relu-dst</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=relu-dst --alpha=0 --beta=0 384x384</details>|0.00269|0.00244|$${\color{green}1.1\times}$$|
|<details><summary>eltwise alg=swish</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=swish --alpha=-2 --beta=0 384x384</details>|0.00977|0.00586|$${\color{green}1.67\times}$$|
|<details><summary>eltwise alg=swish</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=swish --alpha=-2 --beta=0 384x384</details>|0.00977|0.00586|$${\color{green}1.67\times}$$|
|<details><summary>eltwise alg=linear</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=linear --alpha=-2 --beta=3 384x384</details>|0.00293|0.00244|$${\color{green}1.2\times}$$|
|<details><summary>eltwise alg=linear</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=linear --alpha=-2 --beta=3 384x384</details>|0.00293|0.00244|$${\color{green}1.2\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=ab --dtag=Ab8a 384x384</details>|0.00415|0.00366|$${\color{green}1.13\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=ba --dtag=Ab4a 384x384</details>|0.00488|0.00464|$${\color{green}1.05\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=ba --dtag=Ab8a 384x384</details>|0.00464|0.00439|$${\color{green}1.06\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=abx --dtag=abx 8x256x15x15</details>|0.133|0.0144|$${\color{green}9.22\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=abx --dtag=abx 8x256x15x15</details>|0.00391|0.00244|$${\color{green}1.6\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=axb --dtag=axb 8x256x15x15</details>|0.00391|0.00244|$${\color{green}1.6\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx4b --dtag=aBx4b 8x256x15x15</details>|0.00391|0.00244|$${\color{green}1.6\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx8b --dtag=aBx8b 8x256x15x15</details>|0.00391|0.00244|$${\color{green}1.6\times}$$|

### c8g

| problem | oneDNN (v3.12) time(ms) | oneDNN (ddbe7c) time(ms) | speedup (>1 is faster) |
| :---: | :---: | :---: | :---:|
|<details><summary>matmul</summary>--mode=P --max-ms-per-prb=300 --matmul 12x128x64:12x64x128-n"encoder:QK-matmul:12"</details>|0.0312|0.0269|$${\color{green}1.16\times}$$|
|<details><summary>matmul dt=s8:s8:f32 bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 --bia-dt=f32 --bia-mask=4 12x128x64:12x64x128-n"encoder:QK-matmul:12"</details>|0.0105|0.00952|$${\color{green}1.1\times}$$|
|<details><summary>matmul dt=s8:s8:f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 12x128x64:12x64x128-n"encoder:QK-matmul:12"</details>|0.01|0.00903|$${\color{green}1.11\times}$$|
|<details><summary>matmul</summary>--mode=P --max-ms-per-prb=300 --matmul 12x128x128:12x128x64-n"encoder:WV-matmul:12"</details>|0.03|0.0256|$${\color{green}1.17\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --attr-fpmath=bf16 112x2048:2048x1000-n"resnet:ip1*1"</details>|0.461|0.211|$${\color{green}2.18\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --attr-fpmath=bf16 64x2048:2048x1000-n"resnet-sparse:ip1*1"</details>|0.264|0.12|$${\color{green}2.21\times}$$|
|<details><summary>matmul</summary>--mode=P --max-ms-per-prb=300 --matmul --attr-fpmath=bf16 12x128x64:12x64x128-n"encoder:QK-matmul:12"</details>|0.02|0.0151|$${\color{green}1.32\times}$$|
|<details><summary>matmul</summary>--mode=P --max-ms-per-prb=300 --matmul --attr-fpmath=bf16 12x128x128:12x128x64-n"encoder:WV-matmul:12"</details>|0.0193|0.0144|$${\color{green}1.34\times}$$|
|<details><summary>matmul dt=f16:f16:f16</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=f16:f16:f16 12x128x64:12x64x128-n"encoder:QK-matmul:12"</details>|0.0305|0.0254|$${\color{green}1.2\times}$$|
|<details><summary>matmul dt=f16:f16:f16</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=f16:f16:f16 12x128x128:12x128x64-n"encoder:WV-matmul:12"</details>|0.0293|0.0244|$${\color{green}1.2\times}$$|
|<details><summary>eltwise alg=gelu-erf</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=gelu-erf --alpha=0 --beta=0 1536x384</details>|0.107|0.0332|$${\color{green}3.24\times}$$|
|<details><summary>eltwise dt=bf16 alg=gelu-erf</summary>--mode=P --max-ms-per-prb=300 --eltwise --dt=bf16 --alg=gelu-erf --alpha=0 --beta=0 1536x384</details>|0.12|0.0173|$${\color{green}6.9\times}$$|
|<details><summary>eltwise alg=gelu-erf</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=gelu-erf --alpha=0 --beta=0 384x384</details>|0.0283|0.00952|$${\color{green}2.97\times}$$|
|<details><summary>eltwise alg=gelu-erf</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=gelu-erf --alpha=0 --beta=0 384x384</details>|0.0283|0.00952|$${\color{green}2.97\times}$$|
|<details><summary>eltwise alg=relu-dst</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=relu-dst --alpha=0 --beta=0 384x384</details>|0.00269|0.00244|$${\color{green}1.1\times}$$|
|<details><summary>eltwise alg=relu</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=relu --alpha=-2 --beta=0 384x384</details>|0.00342|0.00293|$${\color{green}1.17\times}$$|
|<details><summary>eltwise alg=swish</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=swish --alpha=-2 --beta=0 384x384</details>|0.0132|0.00659|$${\color{green}2\times}$$|
|<details><summary>eltwise alg=relu</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=relu --alpha=-2 --beta=0 384x384</details>|0.00342|0.00293|$${\color{green}1.17\times}$$|
|<details><summary>eltwise alg=swish</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=swish --alpha=-2 --beta=0 384x384</details>|0.0132|0.00659|$${\color{green}2\times}$$|
|<details><summary>eltwise alg=linear</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=linear --alpha=-2 --beta=3 384x384</details>|0.00342|0.00269|$${\color{green}1.27\times}$$|
|<details><summary>eltwise alg=linear</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=linear --alpha=-2 --beta=3 384x384</details>|0.00342|0.00269|$${\color{green}1.27\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=ab --dtag=Ab4a 384x384</details>|0.00537|0.00415|$${\color{green}1.29\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=abx --dtag=aBx4b 8x256x15x15</details>|0.0121|0.00928|$${\color{green}1.3\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=abx --dtag=abx 8x256x15x15</details>|0.0938|0.0127|$${\color{green}7.38\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=abx --dtag=abx 8x256x15x15</details>|0.00366|0.00244|$${\color{green}1.5\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=axb --dtag=axb 8x256x15x15</details>|0.00366|0.00244|$${\color{green}1.5\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx4b --dtag=aBx4b 8x256x15x15</details>|0.00366|0.00244|$${\color{green}1.5\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx8b --dtag=aBx8b 8x256x15x15</details>|0.00366|0.00244|$${\color{green}1.5\times}$$|