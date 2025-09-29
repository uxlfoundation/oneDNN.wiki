# AArch64 testing Status
## Unit test results
### c7g
:white_check_mark: unit tests passed





### c6g
:white_check_mark: unit tests passed






## Performance test results
### c7g
| problem | oneDNN (v3.9) time(ms) | oneDNN (2d52) time(ms) | speedup (>1 is faster) |
| :---: | :---: | :---: | :---:|
|--matmul --dt=s8:s8:f32 --bia-dt=f32 --bia-mask=4 12x128x128:12x128x64-n"encoder:WV-matmul:12"|0.00928|0.00977|$${\color{red}0.95\times}$$|
|--eltwise --alg=relu --alpha=-2 --beta=0 384x384|0.00293|0.00317|$${\color{red}0.923\times}$$|
|--eltwise --tag=axb --alg=relu --alpha=-2 --beta=0 384x384|0.00293|0.00317|$${\color{red}0.923\times}$$|
|--eltwise --alg=linear --alpha=-2 --beta=3 384x384|0.00269|0.00293|$${\color{red}0.917\times}$$|
|--eltwise --tag=axb --alg=linear --alpha=-2 --beta=3 384x384|0.00269|0.00293|$${\color{red}0.917\times}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=ba --dtag=Ab8a 384x384|0.00439|0.00464|$${\color{red}0.947\times}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=abx --dtag=aBx8b 8x256x7x7|0.00366|0.00342|$${\color{green}1.07\times}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx4b --dtag=aBx8b 8x256x7x7|0.00464|0.00439|$${\color{green}1.06\times}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=axb --dtag=axb 8x256x7x7|0.00439|0.00464|$${\color{red}0.947\times}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx4b --dtag=aBx4b 8x256x7x7|0.00439|0.00464|$${\color{red}0.947\times}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=abx --dtag=aBx8b 8x256x7x7|0.00464|0.00439|$${\color{green}1.06\times}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx4b --dtag=aBx8b 8x256x7x7|0.00464|0.00439|$${\color{green}1.06\times}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx8b --dtag=abx 8x256x7x7|0.00464|0.00439|$${\color{green}1.06\times}$$|




# AArch64 Testing Status
## Unit test results
### c6g
:white_check_mark: unit tests passed



### c7g
:white_check_mark: unit tests passed


## Performance test results
### c7g
| problem | oneDNN (v3.9) time(ms) | oneDNN (6286) time(ms) | speedup (>1 is faster) |
| :---: | :---: | :---: | :---:|
|<details><summary>eltwise</summary>--mode=P --eltwise --alg=relu-dst --alpha=0 --beta=0 384x384</details>|0.00244|0.00269|$${\color{red}0.909\times}$$|
|<details><summary>eltwise</summary>--mode=P --eltwise --tag=axb --alg=relu-dst --alpha=0 --beta=0 384x384</details>|0.00244|0.00269|$${\color{red}0.909\times}$$|
|<details><summary>eltwise</summary>--mode=P --eltwise --alg=relu --alpha=-2 --beta=0 384x384</details>|0.00293|0.00317|$${\color{red}0.923\times}$$|
|<details><summary>eltwise</summary>--mode=P --eltwise --tag=axb --alg=relu --alpha=-2 --beta=0 384x384</details>|0.00293|0.00317|$${\color{red}0.923\times}$$|
|<details><summary>eltwise</summary>--mode=P --eltwise --alg=linear --alpha=-2 --beta=3 384x384</details>|0.00269|0.00293|$${\color{red}0.917\times}$$|
|<details><summary>eltwise</summary>--mode=P --eltwise --tag=axb --alg=linear --alpha=-2 --beta=3 384x384</details>|0.00269|0.00293|$${\color{red}0.917\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32 dtag=aBx8b</summary>--mode=P --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=abx --dtag=aBx8b 8x256x7x7</details>|0.00366|0.00342|$${\color{green}1.07\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32 dtag=aBx4b</summary>--mode=P --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx4b --dtag=aBx4b 8x256x7x7</details>|0.00391|0.00415|$${\color{red}0.941\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32 dtag=aBx8b</summary>--mode=P --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx4b --dtag=aBx8b 8x256x7x7</details>|0.00439|0.00464|$${\color{red}0.947\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8 dtag=aBx8b</summary>--mode=P --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=abx --dtag=aBx8b 8x256x7x7</details>|0.00464|0.00439|$${\color{green}1.06\times}$$|

