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

| problem | oneDNN (v3.12) time(ms) | oneDNN (a244fe) time(ms) | speedup (>1 is faster) |
| :---: | :---: | :---: | :---:|
|<details><summary>eltwise alg=gelu-erf</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=gelu-erf --alpha=0 --beta=0 1536x384</details>|0.0608|0.0334|$${\color{green}1.82\times}$$|
|<details><summary>eltwise dt=bf16 alg=gelu-erf</summary>--mode=P --max-ms-per-prb=300 --eltwise --dt=bf16 --alg=gelu-erf --alpha=0 --beta=0 1536x384</details>|0.0645|0.0198|$${\color{green}3.26\times}$$|
|<details><summary>eltwise alg=gelu-erf</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=gelu-erf --alpha=0 --beta=0 384x384</details>|0.0168|0.00977|$${\color{green}1.73\times}$$|
|<details><summary>eltwise alg=gelu-erf</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=gelu-erf --alpha=0 --beta=0 384x384</details>|0.0168|0.00977|$${\color{green}1.73\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=ab --dtag=Ab8a 384x384</details>|0.00415|0.00366|$${\color{green}1.13\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=ba --dtag=Ab4a 384x384</details>|0.00488|0.00476|$${\color{green}1.03\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=abx --dtag=abx 8x256x15x15</details>|0.00391|0.00269|$${\color{green}1.45\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=axb --dtag=axb 8x256x15x15</details>|0.00391|0.00269|$${\color{green}1.45\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx4b --dtag=aBx4b 8x256x15x15</details>|0.00391|0.00269|$${\color{green}1.45\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx8b --dtag=aBx8b 8x256x15x15</details>|0.00391|0.00269|$${\color{green}1.45\times}$$|

### c8g

| problem | oneDNN (v3.12) time(ms) | oneDNN (a244fe) time(ms) | speedup (>1 is faster) |
| :---: | :---: | :---: | :---:|
|<details><summary>eltwise alg=gelu-erf</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=gelu-erf --alpha=0 --beta=0 1536x384</details>|0.107|0.0332|$${\color{green}3.24\times}$$|
|<details><summary>eltwise dt=bf16 alg=gelu-erf</summary>--mode=P --max-ms-per-prb=300 --eltwise --dt=bf16 --alg=gelu-erf --alpha=0 --beta=0 1536x384</details>|0.119|0.0173|$${\color{green}6.89\times}$$|
|<details><summary>eltwise alg=gelu-erf</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=gelu-erf --alpha=0 --beta=0 384x384</details>|0.0283|0.00952|$${\color{green}2.97\times}$$|
|<details><summary>eltwise alg=relu-dst</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=relu-dst --alpha=0 --beta=0 384x384</details>|0.00269|0.00244|$${\color{green}1.1\times}$$|
|<details><summary>eltwise alg=gelu-erf</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=gelu-erf --alpha=0 --beta=0 384x384</details>|0.0283|0.00952|$${\color{green}2.97\times}$$|
|<details><summary>eltwise alg=relu-dst</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=relu-dst --alpha=0 --beta=0 384x384</details>|0.00269|0.00244|$${\color{green}1.1\times}$$|
|<details><summary>eltwise alg=relu</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=relu --alpha=-2 --beta=0 384x384</details>|0.00342|0.00293|$${\color{green}1.17\times}$$|
|<details><summary>eltwise alg=relu</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=relu --alpha=-2 --beta=0 384x384</details>|0.00342|0.00293|$${\color{green}1.17\times}$$|
|<details><summary>eltwise alg=linear</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=linear --alpha=-2 --beta=3 384x384</details>|0.00317|0.00269|$${\color{green}1.18\times}$$|
|<details><summary>eltwise alg=linear</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=linear --alpha=-2 --beta=3 384x384</details>|0.00317|0.00269|$${\color{green}1.18\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=ab --dtag=Ab4a 384x384</details>|0.00537|0.00391|$${\color{green}1.37\times}$$|
|<details><summary>reorder sdt=f32 ddt=bf16</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=bf16 --stag=ab --dtag=BA4b4a 384x384</details>|0.00439|0.00391|$${\color{green}1.12\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=abx --dtag=aBx4b 8x256x15x15</details>|0.012|0.00903|$${\color{green}1.32\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=abx --dtag=abx 8x256x15x15</details>|0.0935|0.0815|$${\color{green}1.15\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=abx --dtag=abx 8x256x15x15</details>|0.00342|0.0022|$${\color{green}1.56\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=axb --dtag=axb 8x256x15x15</details>|0.00342|0.0022|$${\color{green}1.56\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx4b --dtag=aBx4b 8x256x15x15</details>|0.00342|0.0022|$${\color{green}1.56\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx8b --dtag=aBx8b 8x256x15x15</details>|0.00342|0.0022|$${\color{green}1.56\times}$$|