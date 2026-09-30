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

| problem | oneDNN (v3.12) time(ms) | oneDNN (2d84a2) time(ms) | speedup (>1 is faster) |
| :---: | :---: | :---: | :---:|
|<details><summary>matmul</summary>--mode=P --max-ms-per-prb=300 --matmul 12x128x64:12x64x128-n"encoder:QK-matmul:12"</details>|0.0381|0.0325|$${\color{green}1.17\times}$$|
|<details><summary>matmul dt=s8:s8:f32 bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 --bia-dt=f32 --bia-mask=4 12x128x64:12x64x128-n"encoder:QK-matmul:12"</details>|0.0105|0.0161|$${\color{red}0.652\times}$$|
|<details><summary>matmul dt=s8:s8:f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 12x128x64:12x64x128-n"encoder:QK-matmul:12"</details>|0.0105|0.0161|$${\color{red}0.652\times}$$|
|<details><summary>matmul</summary>--mode=P --max-ms-per-prb=300 --matmul 12x128x128:12x128x64-n"encoder:WV-matmul:12"</details>|0.0347|0.0298|$${\color{green}1.16\times}$$|
|<details><summary>matmul dt=s8:s8:f32 bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 --bia-dt=f32 --bia-mask=4 12x128x128:12x128x64-n"encoder:WV-matmul:12"</details>|0.00977|0.0149|$${\color{red}0.656\times}$$|
|<details><summary>matmul dt=s8:s8:f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 12x128x128:12x128x64-n"encoder:WV-matmul:12"</details>|0.00952|0.0146|$${\color{red}0.65\times}$$|
|<details><summary>matmul dt=s8:s8:f32 bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 --bia-dt=f32 --bia-mask=4 1536x128x64:1536x64x128-n"encoder:QK-matmul:12"</details>|1.38|1.92|$${\color{red}0.72\times}$$|
|<details><summary>matmul dt=s8:s8:f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 1536x128x64:1536x64x128-n"encoder:QK-matmul:12"</details>|1.36|1.92|$${\color{red}0.71\times}$$|
|<details><summary>matmul dt=s8:s8:f32 bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 --bia-dt=f32 --bia-mask=4 1536x128x128:1536x128x64-n"encoder:WV-matmul:12"</details>|0.854|1.53|$${\color{red}0.557\times}$$|
|<details><summary>matmul dt=s8:s8:f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 1536x128x128:1536x128x64-n"encoder:WV-matmul:12"</details>|0.831|1.51|$${\color{red}0.552\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --attr-fpmath=bf16 112x2048:2048x1000-n"resnet:ip1*1"</details>|0.501|0.224|$${\color{green}2.24\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --attr-fpmath=bf16 64x2048:2048x1000-n"resnet-sparse:ip1*1"</details>|0.29|0.129|$${\color{green}2.25\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --bia-mask=4 --attr-fpmath=bf16 12x128x64:12x64x128-n"encoder:QK-matmul:12"</details>|0.0299|0.0139|$${\color{green}2.15\times}$$|
|<details><summary>matmul</summary>--mode=P --max-ms-per-prb=300 --matmul --attr-fpmath=bf16 12x128x64:12x64x128-n"encoder:QK-matmul:12"</details>|0.0186|0.0134|$${\color{green}1.38\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --bia-mask=4 --attr-fpmath=bf16 12x128x128:12x128x64-n"encoder:WV-matmul:12"</details>|0.0298|0.0144|$${\color{green}2.07\times}$$|
|<details><summary>matmul</summary>--mode=P --max-ms-per-prb=300 --matmul --attr-fpmath=bf16 12x128x128:12x128x64-n"encoder:WV-matmul:12"</details>|0.0198|0.0142|$${\color{green}1.4\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --bia-mask=4 --attr-fpmath=bf16 1536x128x64:1536x64x128-n"encoder:QK-matmul:12"</details>|3.62|1.55|$${\color{green}2.33\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --bia-mask=4 --attr-fpmath=bf16 1536x128x128:1536x128x64-n"encoder:WV-matmul:12"</details>|3.79|1.85|$${\color{green}2.05\times}$$|
|<details><summary>matmul dt=f16:f16:f16</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=f16:f16:f16 12x128x64:12x64x128-n"encoder:QK-matmul:12"</details>|0.0361|0.031|$${\color{green}1.17\times}$$|
|<details><summary>matmul dt=f16:f16:f16</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=f16:f16:f16 12x128x128:12x128x64-n"encoder:WV-matmul:12"</details>|0.0352|0.0303|$${\color{green}1.16\times}$$|
|<details><summary>eltwise alg=gelu-erf</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=gelu-erf --alpha=0 --beta=0 1536x384</details>|0.0608|0.0334|$${\color{green}1.82\times}$$|
|<details><summary>eltwise dt=bf16 alg=gelu-erf</summary>--mode=P --max-ms-per-prb=300 --eltwise --dt=bf16 --alg=gelu-erf --alpha=0 --beta=0 1536x384</details>|0.0645|0.0198|$${\color{green}3.26\times}$$|
|<details><summary>eltwise alg=gelu-erf</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=gelu-erf --alpha=0 --beta=0 384x384</details>|0.0168|0.00977|$${\color{green}1.73\times}$$|
|<details><summary>eltwise alg=gelu-erf</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=gelu-erf --alpha=0 --beta=0 384x384</details>|0.0168|0.00977|$${\color{green}1.73\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=abx --dtag=abx 8x256x15x15</details>|0.00391|0.00269|$${\color{green}1.45\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=axb --dtag=axb 8x256x15x15</details>|0.00391|0.00269|$${\color{green}1.45\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx4b --dtag=aBx4b 8x256x15x15</details>|0.00391|0.00269|$${\color{green}1.45\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx8b --dtag=aBx8b 8x256x15x15</details>|0.00391|0.00269|$${\color{green}1.45\times}$$|

### c8g

| problem | oneDNN (v3.12) time(ms) | oneDNN (2d84a2) time(ms) | speedup (>1 is faster) |
| :---: | :---: | :---: | :---:|
|<details><summary>matmul</summary>--mode=P --max-ms-per-prb=300 --matmul 12x128x64:12x64x128-n"encoder:QK-matmul:12"</details>|0.0312|0.0269|$${\color{green}1.16\times}$$|
|<details><summary>matmul dt=s8:s8:f32 bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 --bia-dt=f32 --bia-mask=4 12x128x64:12x64x128-n"encoder:QK-matmul:12"</details>|0.01|0.0142|$${\color{red}0.707\times}$$|
|<details><summary>matmul dt=s8:s8:f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 12x128x64:12x64x128-n"encoder:QK-matmul:12"</details>|0.00952|0.0142|$${\color{red}0.672\times}$$|
|<details><summary>matmul</summary>--mode=P --max-ms-per-prb=300 --matmul 12x128x128:12x128x64-n"encoder:WV-matmul:12"</details>|0.03|0.0256|$${\color{green}1.17\times}$$|
|<details><summary>matmul dt=s8:s8:f32 bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 --bia-dt=f32 --bia-mask=4 12x128x128:12x128x64-n"encoder:WV-matmul:12"</details>|0.00903|0.0134|$${\color{red}0.673\times}$$|
|<details><summary>matmul dt=s8:s8:f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 12x128x128:12x128x64-n"encoder:WV-matmul:12"</details>|0.00879|0.0134|$${\color{red}0.655\times}$$|
|<details><summary>matmul dt=s8:s8:f32 bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 --bia-dt=f32 --bia-mask=4 1536x128x64:1536x64x128-n"encoder:QK-matmul:12"</details>|0.979|1.68|$${\color{red}0.584\times}$$|
|<details><summary>matmul dt=s8:s8:f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 1536x128x64:1536x64x128-n"encoder:QK-matmul:12"</details>|0.962|1.63|$${\color{red}0.592\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --bia-mask=4 1536x128x128:1536x128x64-n"encoder:WV-matmul:12"</details>|3.26|3.64|$${\color{red}0.894\times}$$|
|<details><summary>matmul dt=s8:s8:f32 bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 --bia-dt=f32 --bia-mask=4 1536x128x128:1536x128x64-n"encoder:WV-matmul:12"</details>|0.722|1.4|$${\color{red}0.515\times}$$|
|<details><summary>matmul dt=s8:s8:f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 1536x128x128:1536x128x64-n"encoder:WV-matmul:12"</details>|0.708|1.37|$${\color{red}0.515\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --attr-fpmath=bf16 112x2048:2048x1000-n"resnet:ip1*1"</details>|0.461|0.211|$${\color{green}2.18\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --attr-fpmath=bf16 64x2048:2048x1000-n"resnet-sparse:ip1*1"</details>|0.264|0.12|$${\color{green}2.2\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --bia-mask=4 --attr-fpmath=bf16 12x128x64:12x64x128-n"encoder:QK-matmul:12"</details>|0.0256|0.0154|$${\color{green}1.67\times}$$|
|<details><summary>matmul</summary>--mode=P --max-ms-per-prb=300 --matmul --attr-fpmath=bf16 12x128x64:12x64x128-n"encoder:QK-matmul:12"</details>|0.0198|0.0151|$${\color{green}1.31\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --bia-mask=4 --attr-fpmath=bf16 12x128x128:12x128x64-n"encoder:WV-matmul:12"</details>|0.0266|0.0146|$${\color{green}1.82\times}$$|
|<details><summary>matmul</summary>--mode=P --max-ms-per-prb=300 --matmul --attr-fpmath=bf16 12x128x128:12x128x64-n"encoder:WV-matmul:12"</details>|0.0193|0.0146|$${\color{green}1.32\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --bia-mask=4 --attr-fpmath=bf16 1536x128x64:1536x64x128-n"encoder:QK-matmul:12"</details>|3.25|1.84|$${\color{green}1.77\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --bia-mask=4 --attr-fpmath=bf16 1536x128x128:1536x128x64-n"encoder:WV-matmul:12"</details>|3.26|1.73|$${\color{green}1.88\times}$$|
|<details><summary>matmul dt=f16:f16:f16</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=f16:f16:f16 12x128x64:12x64x128-n"encoder:QK-matmul:12"</details>|0.0305|0.0256|$${\color{green}1.19\times}$$|
|<details><summary>matmul dt=f16:f16:f16</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=f16:f16:f16 12x128x128:12x128x64-n"encoder:WV-matmul:12"</details>|0.0293|0.0244|$${\color{green}1.2\times}$$|
|<details><summary>eltwise alg=gelu-erf</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=gelu-erf --alpha=0 --beta=0 1536x384</details>|0.107|0.033|$${\color{green}3.26\times}$$|
|<details><summary>eltwise dt=bf16 alg=gelu-erf</summary>--mode=P --max-ms-per-prb=300 --eltwise --dt=bf16 --alg=gelu-erf --alpha=0 --beta=0 1536x384</details>|0.12|0.0173|$${\color{green}6.9\times}$$|
|<details><summary>eltwise alg=gelu-erf</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=gelu-erf --alpha=0 --beta=0 384x384</details>|0.0283|0.00952|$${\color{green}2.97\times}$$|
|<details><summary>eltwise alg=relu-dst</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=relu-dst --alpha=0 --beta=0 384x384</details>|0.00269|0.00244|$${\color{green}1.1\times}$$|
|<details><summary>eltwise alg=gelu-erf</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=gelu-erf --alpha=0 --beta=0 384x384</details>|0.0283|0.00952|$${\color{green}2.97\times}$$|
|<details><summary>eltwise alg=relu-dst</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=relu-dst --alpha=0 --beta=0 384x384</details>|0.00269|0.00244|$${\color{green}1.1\times}$$|
|<details><summary>eltwise alg=relu</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=relu --alpha=-2 --beta=0 384x384</details>|0.00342|0.00293|$${\color{green}1.17\times}$$|
|<details><summary>eltwise alg=relu</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=relu --alpha=-2 --beta=0 384x384</details>|0.00342|0.00293|$${\color{green}1.17\times}$$|
|<details><summary>eltwise alg=linear</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=linear --alpha=-2 --beta=3 384x384</details>|0.0033|0.00244|$${\color{green}1.35\times}$$|
|<details><summary>eltwise alg=linear</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=linear --alpha=-2 --beta=3 384x384</details>|0.00317|0.00244|$${\color{green}1.3\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=ab --dtag=Ab4a 384x384</details>|0.00537|0.00415|$${\color{green}1.29\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=abx --dtag=aBx4b 8x256x15x15</details>|0.012|0.00928|$${\color{green}1.29\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=abx --dtag=abx 8x256x15x15</details>|0.00342|0.00244|$${\color{green}1.4\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=axb --dtag=axb 8x256x15x15</details>|0.00342|0.00244|$${\color{green}1.4\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx4b --dtag=aBx4b 8x256x15x15</details>|0.00342|0.00244|$${\color{green}1.4\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx8b --dtag=aBx8b 8x256x15x15</details>|0.00342|0.00244|$${\color{green}1.4\times}$$|