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

| problem | oneDNN (v3.9) time(ms) | oneDNN (b49f9c) time(ms) | speedup (>1 is faster) |
| :---: | :---: | :---: | :---:|
|<details><summary>eltwise alg=exp</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=exp --alpha=0 --beta=0 384x384</details>|0.0103|0.00708|$${\color{green}1.45\times}$$|
|<details><summary>eltwise alg=exp-dst</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=exp-dst --alpha=0 --beta=0 384x384</details>|0.0103|0.00708|$${\color{green}1.45\times}$$|
|<details><summary>eltwise alg=relu-dst</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=relu-dst --alpha=0 --beta=0 384x384</details>|0.00244|0.00269|$${\color{red}0.909\times}$$|
|<details><summary>eltwise alg=exp</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=exp --alpha=0 --beta=0 384x384</details>|0.0103|0.00708|$${\color{green}1.45\times}$$|
|<details><summary>eltwise alg=exp-dst</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=exp-dst --alpha=0 --beta=0 384x384</details>|0.0103|0.00708|$${\color{green}1.45\times}$$|
|<details><summary>eltwise alg=relu-dst</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=relu-dst --alpha=0 --beta=0 384x384</details>|0.00244|0.00269|$${\color{red}0.909\times}$$|
|<details><summary>eltwise alg=elu</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=elu --alpha=-2 --beta=0 384x384</details>|0.0107|0.0083|$${\color{green}1.29\times}$$|
|<details><summary>eltwise alg=relu</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=relu --alpha=-2 --beta=0 384x384</details>|0.00293|0.00317|$${\color{red}0.923\times}$$|
|<details><summary>eltwise alg=swish</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=swish --alpha=-2 --beta=0 384x384</details>|0.0181|0.0127|$${\color{green}1.42\times}$$|
|<details><summary>eltwise alg=elu</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=elu --alpha=-2 --beta=0 384x384</details>|0.0107|0.0083|$${\color{green}1.29\times}$$|
|<details><summary>eltwise alg=swish</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=swish --alpha=-2 --beta=0 384x384</details>|0.0181|0.0127|$${\color{green}1.42\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=ab --dtag=Ab8a 384x384</details>|0.00366|0.00415|$${\color{red}0.882\times}$$|
|<details><summary>reorder sdt=f32 ddt=bf16</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=bf16 --stag=ab --dtag=BA8b4a 384x384</details>|0.00854|0.00537|$${\color{green}1.59\times}$$|
|<details><summary>reorder sdt=f32 ddt=bf16</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=bf16 --stag=ab --dtag=BA4b4a 384x384</details>|0.00903|0.00562|$${\color{green}1.61\times}$$|
|<details><summary>reorder sdt=f32 ddt=bf16</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=bf16 --stag=ba --dtag=BA8b4a 384x384</details>|0.0083|0.00562|$${\color{green}1.48\times}$$|
|<details><summary>reorder sdt=f32 ddt=bf16</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=bf16 --stag=ba --dtag=BA4b4a 384x384</details>|0.0083|0.00562|$${\color{green}1.48\times}$$|
|<details><summary>reorder sdt=bf16 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=bf16 --ddt=f32 --stag=BA8b4a --dtag=ba 384x384</details>|0.00659|0.00342|$${\color{green}1.93\times}$$|
|<details><summary>reorder sdt=bf16 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=bf16 --ddt=f32 --stag=BA4b4a --dtag=ba 384x384</details>|0.00659|0.00342|$${\color{green}1.93\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=abx --dtag=abx 8x256x15x15</details>|0.0115|0.00415|$${\color{green}2.76\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=axb --dtag=axb 8x256x15x15</details>|0.0115|0.00415|$${\color{green}2.76\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=axb --dtag=aBx4b 8x256x15x15</details>|0.0159|0.0142|$${\color{green}1.12\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx4b --dtag=axb 8x256x15x15</details>|0.0151|0.00806|$${\color{green}1.88\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx4b --dtag=aBx4b 8x256x15x15</details>|0.0115|0.00415|$${\color{green}2.76\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx4b --dtag=aBx8b 8x256x15x15</details>|0.0132|0.00464|$${\color{green}2.84\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx8b --dtag=aBx4b 8x256x15x15</details>|0.0129|0.00488|$${\color{green}2.65\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx8b --dtag=aBx8b 8x256x15x15</details>|0.0115|0.00415|$${\color{green}2.76\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=axb --dtag=axb 8x256x15x15</details>|0.0208|0.0144|$${\color{green}1.44\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=axb --dtag=aBx4b 8x256x15x15</details>|0.0425|0.0176|$${\color{green}2.42\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx4b --dtag=axb 8x256x15x15</details>|0.0437|0.0183|$${\color{green}2.39\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx4b --dtag=aBx4b 8x256x15x15</details>|0.0208|0.0144|$${\color{green}1.44\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx4b --dtag=aBx8b 8x256x15x15</details>|0.043|0.0149|$${\color{green}2.89\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx8b --dtag=aBx4b 8x256x15x15</details>|0.0417|0.0149|$${\color{green}2.8\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx8b --dtag=aBx8b 8x256x15x15</details>|0.0208|0.0144|$${\color{green}1.44\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=abx --dtag=abx 8x256x15x15</details>|0.0139|0.00781|$${\color{green}1.78\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=axb --dtag=axb 8x256x15x15</details>|0.0139|0.00781|$${\color{green}1.78\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=axb --dtag=aBx4b 8x256x15x15</details>|0.0254|0.00806|$${\color{green}3.15\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx4b --dtag=axb 8x256x15x15</details>|0.026|0.00928|$${\color{green}2.8\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx4b --dtag=aBx4b 8x256x15x15</details>|0.0139|0.00781|$${\color{green}1.78\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx4b --dtag=aBx8b 8x256x15x15</details>|0.0256|0.00781|$${\color{green}3.28\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx8b --dtag=aBx4b 8x256x15x15</details>|0.0251|0.00781|$${\color{green}3.22\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx8b --dtag=aBx8b 8x256x15x15</details>|0.0139|0.00781|$${\color{green}1.78\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=abx --dtag=abx 8x256x15x15</details>|0.011|0.00391|$${\color{green}2.81\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=axb --dtag=axb 8x256x15x15</details>|0.011|0.00391|$${\color{green}2.81\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=axb --dtag=aBx4b 8x256x15x15</details>|0.0132|0.0061|$${\color{green}2.16\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx4b --dtag=axb 8x256x15x15</details>|0.0142|0.00635|$${\color{green}2.23\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx4b --dtag=aBx4b 8x256x15x15</details>|0.011|0.00391|$${\color{green}2.81\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx4b --dtag=aBx8b 8x256x15x15</details>|0.0132|0.00439|$${\color{green}3\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx8b --dtag=aBx4b 8x256x15x15</details>|0.0129|0.00439|$${\color{green}2.94\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx8b --dtag=aBx8b 8x256x15x15</details>|0.011|0.00415|$${\color{green}2.65\times}$$|

### c8g

| problem | oneDNN (v3.9) time(ms) | oneDNN (854f90) time(ms) | speedup (>1 is faster) |
| :---: | :---: | :---: | :---:|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 112x2048:2048x1000-n"resnet:ip1*1"</details>|2.02|0.549|$${\color{green}3.69\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 64x2048:2048x1000-n"resnet-sparse:ip1*1"</details>|0.88|0.315|$${\color{green}2.79\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --bia-mask=4 12x128x64:12x64x128-n"encoder:QK-matmul:12"</details>|0.114|0.0295|$${\color{green}3.87\times}$$|
|<details><summary>matmul dt=s8:s8:f32 bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 --bia-dt=f32 --bia-mask=4 12x128x64:12x64x128-n"encoder:QK-matmul:12"</details>|0.248|0.00952|$${\color{green}26\times}$$|
|<details><summary>matmul dt=s8:s8:f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 12x128x64:12x64x128-n"encoder:QK-matmul:12"</details>|0.226|0.00928|$${\color{green}24.3\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --bia-mask=4 12x128x128:12x128x64-n"encoder:WV-matmul:12"</details>|0.0901|0.0298|$${\color{green}3.02\times}$$|
|<details><summary>matmul dt=s8:s8:f32 bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 --bia-dt=f32 --bia-mask=4 12x128x128:12x128x64-n"encoder:WV-matmul:12"</details>|0.219|0.00879|$${\color{green}25\times}$$|
|<details><summary>matmul dt=s8:s8:f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 12x128x128:12x128x64-n"encoder:WV-matmul:12"</details>|0.208|0.00879|$${\color{green}23.6\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --bia-mask=4 1536x128x64:1536x64x128-n"encoder:QK-matmul:12"</details>|12.5|3.77|$${\color{green}3.32\times}$$|
|<details><summary>matmul dt=s8:s8:f32 bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 --bia-dt=f32 --bia-mask=4 1536x128x64:1536x64x128-n"encoder:QK-matmul:12"</details>|26.7|0.971|$${\color{green}27.4\times}$$|
|<details><summary>matmul dt=s8:s8:f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 1536x128x64:1536x64x128-n"encoder:QK-matmul:12"</details>|23.4|0.954|$${\color{green}24.6\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --bia-mask=4 1536x128x128:1536x128x64-n"encoder:WV-matmul:12"</details>|8.91|3.7|$${\color{green}2.41\times}$$|
|<details><summary>matmul dt=s8:s8:f32 bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 --bia-dt=f32 --bia-mask=4 1536x128x128:1536x128x64-n"encoder:WV-matmul:12"</details>|22.4|0.726|$${\color{green}30.9\times}$$|
|<details><summary>matmul dt=s8:s8:f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 1536x128x128:1536x128x64-n"encoder:WV-matmul:12"</details>|20.8|0.71|$${\color{green}29.3\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --attr-fpmath=bf16 112x2048:2048x1000-n"resnet:ip1*1"</details>|2.02|0.549|$${\color{green}3.69\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --attr-fpmath=bf16 64x2048:2048x1000-n"resnet-sparse:ip1*1"</details>|0.88|0.315|$${\color{green}2.8\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --bia-mask=4 --attr-fpmath=bf16 12x128x64:12x64x128-n"encoder:QK-matmul:12"</details>|0.115|0.0295|$${\color{green}3.9\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --bia-mask=4 --attr-fpmath=bf16 12x128x128:12x128x64-n"encoder:WV-matmul:12"</details>|0.0898|0.0298|$${\color{green}3.02\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --bia-mask=4 --attr-fpmath=bf16 1536x128x64:1536x64x128-n"encoder:QK-matmul:12"</details>|12.5|3.77|$${\color{green}3.32\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --bia-mask=4 --attr-fpmath=bf16 1536x128x128:1536x128x64-n"encoder:WV-matmul:12"</details>|8.91|3.7|$${\color{green}2.41\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D g1mb50ic3ih224oc64oh112kh7sh2ph3n"resnet-50:conv1"</details>|31.5|12|$${\color{green}2.62\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D --attr-fpmath=bf16 g1mb50ic3ih224oc64oh112kh7sh2ph3n"resnet-50:conv1"</details>|31.5|12.1|$${\color{green}2.61\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv g1mb50ic3ih224oc64oh112kh7sh2ph3n"resnet-50:conv1"</details>|32.9|12.1|$${\color{green}2.72\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --attr-fpmath=bf16 g1mb50ic3ih224oc64oh112kh7sh2ph3n"resnet-50:conv1"</details>|32.8|12.1|$${\color{green}2.7\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D g1mb50ic256ih56oc512oh28kh1sh2ph0n"resnet-50:res3a-branch1"</details>|41|12.1|$${\color{green}3.4\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D --attr-fpmath=bf16 g1mb50ic256ih56oc512oh28kh1sh2ph0n"resnet-50:res3a-branch1"</details>|41.1|12.1|$${\color{green}3.4\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv g1mb50ic256ih56oc512oh28kh1sh2ph0n"resnet-50:res3a-branch1"</details>|41.2|12.2|$${\color{green}3.39\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --attr-fpmath=bf16 g1mb50ic256ih56oc512oh28kh1sh2ph0n"resnet-50:res3a-branch1"</details>|41.1|12.1|$${\color{green}3.38\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D g1mb50ic256ih56oc128oh28kh1sh2ph0n"resnet-50:res3a-branch2a"</details>|7.92|3.06|$${\color{green}2.59\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D --attr-fpmath=bf16 g1mb50ic256ih56oc128oh28kh1sh2ph0n"resnet-50:res3a-branch2a"</details>|7.92|3.06|$${\color{green}2.59\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv g1mb50ic256ih56oc128oh28kh1sh2ph0n"resnet-50:res3a-branch2a"</details>|7.98|3.08|$${\color{green}2.59\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --attr-fpmath=bf16 g1mb50ic256ih56oc128oh28kh1sh2ph0n"resnet-50:res3a-branch2a"</details>|7.97|3.08|$${\color{green}2.59\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D g1mb50ic512ih28oc1024oh14kh1sh2ph0n"resnet-50:res4a-branch1"</details>|24.6|13.3|$${\color{green}1.85\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D --attr-fpmath=bf16 g1mb50ic512ih28oc1024oh14kh1sh2ph0n"resnet-50:res4a-branch1"</details>|24.6|13.3|$${\color{green}1.86\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv g1mb50ic512ih28oc1024oh14kh1sh2ph0n"resnet-50:res4a-branch1"</details>|24.7|13.3|$${\color{green}1.85\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --attr-fpmath=bf16 g1mb50ic512ih28oc1024oh14kh1sh2ph0n"resnet-50:res4a-branch1"</details>|24.7|13.3|$${\color{green}1.85\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D g1mb50ic512ih28oc256oh14kh1sh2ph0n"resnet-50:res4a-branch2a"</details>|6.77|3.31|$${\color{green}2.05\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D --attr-fpmath=bf16 g1mb50ic512ih28oc256oh14kh1sh2ph0n"resnet-50:res4a-branch2a"</details>|6.77|3.31|$${\color{green}2.05\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv g1mb50ic512ih28oc256oh14kh1sh2ph0n"resnet-50:res4a-branch2a"</details>|6.8|3.33|$${\color{green}2.04\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --attr-fpmath=bf16 g1mb50ic512ih28oc256oh14kh1sh2ph0n"resnet-50:res4a-branch2a"</details>|6.8|3.33|$${\color{green}2.04\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D g1mb50ic1024ih14oc2048oh7kh1sh2ph0n"resnet-50:res5a-branch1"</details>|25.4|14.8|$${\color{green}1.71\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D --attr-fpmath=bf16 g1mb50ic1024ih14oc2048oh7kh1sh2ph0n"resnet-50:res5a-branch1"</details>|25.4|14.8|$${\color{green}1.71\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv g1mb50ic1024ih14oc2048oh7kh1sh2ph0n"resnet-50:res5a-branch1"</details>|25.5|14.9|$${\color{green}1.71\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --attr-fpmath=bf16 g1mb50ic1024ih14oc2048oh7kh1sh2ph0n"resnet-50:res5a-branch1"</details>|25.5|14.9|$${\color{green}1.71\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D g1mb50ic1024ih14oc512oh7kh1sh2ph0n"resnet-50:res5a-branch2a"</details>|11|3.7|$${\color{green}2.97\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D --attr-fpmath=bf16 g1mb50ic1024ih14oc512oh7kh1sh2ph0n"resnet-50:res5a-branch2a"</details>|11|3.7|$${\color{green}2.96\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv g1mb50ic1024ih14oc512oh7kh1sh2ph0n"resnet-50:res5a-branch2a"</details>|11|3.72|$${\color{green}2.95\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --attr-fpmath=bf16 g1mb50ic1024ih14oc512oh7kh1sh2ph0n"resnet-50:res5a-branch2a"</details>|11|3.72|$${\color{green}2.95\times}$$|
|<details><summary>eltwise alg=relu-dst</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=relu-dst --alpha=0 --beta=0 384x384</details>|0.00244|0.00269|$${\color{red}0.909\times}$$|
|<details><summary>eltwise alg=tanh</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=tanh --alpha=0 --beta=0 384x384</details>|0.0225|0.0171|$${\color{green}1.31\times}$$|
|<details><summary>eltwise alg=tanh-dst</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=tanh-dst --alpha=0 --beta=0 384x384</details>|0.0225|0.0171|$${\color{green}1.31\times}$$|
|<details><summary>eltwise alg=relu-dst</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=relu-dst --alpha=0 --beta=0 384x384</details>|0.00244|0.00269|$${\color{red}0.909\times}$$|
|<details><summary>eltwise alg=tanh</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=tanh --alpha=0 --beta=0 384x384</details>|0.0225|0.0171|$${\color{green}1.31\times}$$|
|<details><summary>eltwise alg=tanh-dst</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=tanh-dst --alpha=0 --beta=0 384x384</details>|0.0225|0.0171|$${\color{green}1.31\times}$$|
|<details><summary>eltwise alg=swish</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=swish --alpha=-2 --beta=0 384x384</details>|0.0266|0.0173|$${\color{green}1.54\times}$$|
|<details><summary>eltwise alg=swish</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=swish --alpha=-2 --beta=0 384x384</details>|0.0266|0.0176|$${\color{green}1.51\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=ab --dtag=Ab4a 384x384</details>|0.00562|0.00464|$${\color{green}1.21\times}$$|
|<details><summary>reorder sdt=f32 ddt=bf16</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=bf16 --stag=ab --dtag=BA4b4a 384x384</details>|0.00732|0.00415|$${\color{green}1.76\times}$$|
|<details><summary>reorder sdt=f32 ddt=bf16</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=bf16 --stag=ba --dtag=BA8b4a 384x384</details>|0.00708|0.00439|$${\color{green}1.61\times}$$|
|<details><summary>reorder sdt=f32 ddt=bf16</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=bf16 --stag=ba --dtag=BA4b4a 384x384</details>|0.00708|0.00439|$${\color{green}1.61\times}$$|
|<details><summary>reorder sdt=bf16 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=bf16 --ddt=f32 --stag=BA8b4a --dtag=ba 384x384</details>|0.00586|0.00269|$${\color{green}2.18\times}$$|
|<details><summary>reorder sdt=bf16 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=bf16 --ddt=f32 --stag=BA4b4a --dtag=ba 384x384</details>|0.00586|0.00269|$${\color{green}2.18\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=abx --dtag=abx 8x256x15x15</details>|0.00928|0.00415|$${\color{green}2.24\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=axb --dtag=axb 8x256x15x15</details>|0.00928|0.00415|$${\color{green}2.24\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=axb --dtag=aBx4b 8x256x15x15</details>|0.0122|0.00781|$${\color{green}1.56\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx4b --dtag=axb 8x256x15x15</details>|0.0132|0.00684|$${\color{green}1.93\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx4b --dtag=aBx4b 8x256x15x15</details>|0.00928|0.00415|$${\color{green}2.24\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx4b --dtag=aBx8b 8x256x15x15</details>|0.012|0.00439|$${\color{green}2.72\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx8b --dtag=aBx4b 8x256x15x15</details>|0.0117|0.00464|$${\color{green}2.53\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx8b --dtag=aBx8b 8x256x15x15</details>|0.00928|0.00415|$${\color{green}2.24\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=abx --dtag=abx 8x256x15x15</details>|0.0964|0.0837|$${\color{green}1.15\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=axb --dtag=axb 8x256x15x15</details>|0.0154|0.0127|$${\color{green}1.21\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=axb --dtag=aBx4b 8x256x15x15</details>|0.0374|0.0127|$${\color{green}2.94\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx4b --dtag=axb 8x256x15x15</details>|0.0381|0.0134|$${\color{green}2.84\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx4b --dtag=aBx4b 8x256x15x15</details>|0.0159|0.0127|$${\color{green}1.25\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx4b --dtag=aBx8b 8x256x15x15</details>|0.0383|0.0127|$${\color{green}3.02\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx8b --dtag=aBx4b 8x256x15x15</details>|0.0371|0.0127|$${\color{green}2.92\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx8b --dtag=aBx8b 8x256x15x15</details>|0.0159|0.0127|$${\color{green}1.25\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=abx --dtag=abx 8x256x15x15</details>|0.00928|0.00708|$${\color{green}1.31\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=axb --dtag=axb 8x256x15x15</details>|0.00928|0.00708|$${\color{green}1.31\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=axb --dtag=aBx4b 8x256x15x15</details>|0.0234|0.00708|$${\color{green}3.31\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx4b --dtag=axb 8x256x15x15</details>|0.0242|0.00781|$${\color{green}3.09\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx4b --dtag=aBx4b 8x256x15x15</details>|0.00928|0.00708|$${\color{green}1.31\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx4b --dtag=aBx8b 8x256x15x15</details>|0.0234|0.00732|$${\color{green}3.2\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx8b --dtag=aBx4b 8x256x15x15</details>|0.0232|0.00732|$${\color{green}3.17\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx8b --dtag=aBx8b 8x256x15x15</details>|0.00928|0.00708|$${\color{green}1.31\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=abx --dtag=abx 8x256x15x15</details>|0.00879|0.00342|$${\color{green}2.57\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=axb --dtag=axb 8x256x15x15</details>|0.00879|0.00342|$${\color{green}2.57\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=axb --dtag=aBx4b 8x256x15x15</details>|0.0117|0.00488|$${\color{green}2.4\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx4b --dtag=axb 8x256x15x15</details>|0.0122|0.00488|$${\color{green}2.5\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx4b --dtag=aBx4b 8x256x15x15</details>|0.00879|0.00342|$${\color{green}2.57\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx4b --dtag=aBx8b 8x256x15x15</details>|0.012|0.00366|$${\color{green}3.27\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx8b --dtag=aBx4b 8x256x15x15</details>|0.0117|0.00366|$${\color{green}3.2\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx8b --dtag=aBx8b 8x256x15x15</details>|0.00879|0.00342|$${\color{green}2.57\times}$$|