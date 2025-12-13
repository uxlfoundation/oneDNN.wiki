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
| problem | v3.9 p<sub>50</sub>  time(ms) | v3.9 p<sub>10</sub> time (ms)| e7ac8d p<sub>50</sub>  time(ms) | e7ac8d p<sub>10</sub> time (ms) | speedup (>1 is faster) |
|:---:|:---:|:---:|:---:|:---:|:---:|
|<details><summary>eltwise alg=relu-dst</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=relu-dst --alpha=0 --beta=0 384x384</details>|0.0024|0.0022|0.0027|0.0024|$${\color{red}0.909\times}$$|
|<details><summary>eltwise alg=relu-dst</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=relu-dst --alpha=0 --beta=0 384x384</details>|0.0024|0.0022|0.0027|0.0024|$${\color{red}0.909\times}$$|
|<details><summary>reorder sdt=f32 ddt=bf16</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=bf16 --stag=ab --dtag=BA8b4a 384x384</details>|0.0085|0.0083|0.005|0.005|$${\color{green}1.63\times}$$|
|<details><summary>reorder sdt=f32 ddt=bf16</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=bf16 --stag=ab --dtag=BA4b4a 384x384</details>|0.009|0.009|0.0054|0.0054|$${\color{green}1.68\times}$$|
|<details><summary>reorder sdt=f32 ddt=bf16</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=bf16 --stag=ba --dtag=BA8b4a 384x384</details>|0.0083|0.0083|0.0056|0.0054|$${\color{green}1.48\times}$$|
|<details><summary>reorder sdt=f32 ddt=bf16</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=bf16 --stag=ba --dtag=BA4b4a 384x384</details>|0.0083|0.0081|0.0054|0.0054|$${\color{green}1.55\times}$$|
|<details><summary>reorder sdt=bf16 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=bf16 --ddt=f32 --stag=BA8b4a --dtag=ba 384x384</details>|0.0066|0.0066|0.0034|0.0032|$${\color{green}1.93\times}$$|
|<details><summary>reorder sdt=bf16 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=bf16 --ddt=f32 --stag=BA4b4a --dtag=ba 384x384</details>|0.0066|0.0066|0.0034|0.0032|$${\color{green}1.93\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=abx --dtag=abx 8x256x15x15</details>|0.011|0.011|0.0039|0.0039|$${\color{green}2.94\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=axb --dtag=axb 8x256x15x15</details>|0.011|0.011|0.0039|0.0039|$${\color{green}2.94\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=axb --dtag=aBx4b 8x256x15x15</details>|0.016|0.015|0.014|0.014|$${\color{green}1.12\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx4b --dtag=axb 8x256x15x15</details>|0.015|0.015|0.0078|0.0078|$${\color{green}1.94\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx4b --dtag=aBx4b 8x256x15x15</details>|0.012|0.011|0.0039|0.0039|$${\color{green}3\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx4b --dtag=aBx8b 8x256x15x15</details>|0.013|0.013|0.0044|0.0044|$${\color{green}3\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx8b --dtag=aBx4b 8x256x15x15</details>|0.013|0.013|0.0046|0.0046|$${\color{green}2.79\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx8b --dtag=aBx8b 8x256x15x15</details>|0.011|0.011|0.0039|0.0039|$${\color{green}2.94\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=axb --dtag=axb 8x256x15x15</details>|0.021|0.021|0.014|0.014|$${\color{green}1.44\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=axb --dtag=aBx4b 8x256x15x15</details>|0.0425|0.0425|0.018|0.017|$${\color{green}2.42\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx4b --dtag=axb 8x256x15x15</details>|0.0435|0.0435|0.018|0.018|$${\color{green}2.37\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx4b --dtag=aBx4b 8x256x15x15</details>|0.021|0.021|0.014|0.014|$${\color{green}1.43\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx4b --dtag=aBx8b 8x256x15x15</details>|0.043|0.043|0.015|0.015|$${\color{green}2.93\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx8b --dtag=aBx4b 8x256x15x15</details>|0.0417|0.0417|0.015|0.015|$${\color{green}2.85\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx8b --dtag=aBx8b 8x256x15x15</details>|0.021|0.021|0.014|0.014|$${\color{green}1.42\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=abx --dtag=abx 8x256x15x15</details>|0.014|0.014|0.0076|0.0076|$${\color{green}1.84\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=axb --dtag=axb 8x256x15x15</details>|0.014|0.014|0.0076|0.0076|$${\color{green}1.84\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=axb --dtag=aBx4b 8x256x15x15</details>|0.0254|0.0251|0.0081|0.0081|$${\color{green}3.15\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx4b --dtag=axb 8x256x15x15</details>|0.026|0.026|0.009|0.0088|$${\color{green}2.86\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx4b --dtag=aBx4b 8x256x15x15</details>|0.014|0.014|0.0076|0.0076|$${\color{green}1.84\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx4b --dtag=aBx8b 8x256x15x15</details>|0.026|0.025|0.0078|0.0078|$${\color{green}3.28\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx8b --dtag=aBx4b 8x256x15x15</details>|0.0251|0.0251|0.0078|0.0078|$${\color{green}3.22\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx8b --dtag=aBx8b 8x256x15x15</details>|0.014|0.014|0.0076|0.0076|$${\color{green}1.84\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=abx --dtag=abx 8x256x15x15</details>|0.011|0.011|0.0027|0.0027|$${\color{green}4.09\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=axb --dtag=axb 8x256x15x15</details>|0.011|0.011|0.0027|0.0027|$${\color{green}4.09\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=axb --dtag=aBx4b 8x256x15x15</details>|0.013|0.013|0.0059|0.0059|$${\color{green}2.25\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx4b --dtag=axb 8x256x15x15</details>|0.014|0.014|0.0062|0.0061|$${\color{green}2.27\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx4b --dtag=aBx4b 8x256x15x15</details>|0.011|0.011|0.0027|0.0027|$${\color{green}4.09\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx4b --dtag=aBx8b 8x256x15x15</details>|0.013|0.013|0.0042|0.0042|$${\color{green}3.18\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx8b --dtag=aBx4b 8x256x15x15</details>|0.013|0.013|0.0042|0.0042|$${\color{green}3.12\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx8b --dtag=aBx8b 8x256x15x15</details>|0.011|0.011|0.003|0.003|$${\color{green}4.09\times}$$|








### c8g
| problem | oneDNN (v3.9) time(ms) | oneDNN (f07c19) time(ms) | speedup (>1 is faster) |
| :---: | :---: | :---: | :---:|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --bia-mask=4 12x128x64:12x64x128-n"encoder:QK-matmul:12"</details>|0.115|0.098|$${\color{green}1.17\times}$$|
|<details><summary>matmul dt=s8:s8:f32 bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 --bia-dt=f32 --bia-mask=4 12x128x64:12x64x128-n"encoder:QK-matmul:12"</details>|0.256|0.226|$${\color{green}1.13\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --bia-mask=4 12x128x128:12x128x64-n"encoder:WV-matmul:12"</details>|0.0908|0.0818|$${\color{green}1.11\times}$$|
|<details><summary>matmul dt=s8:s8:f32 bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 --bia-dt=f32 --bia-mask=4 12x128x128:12x128x64-n"encoder:WV-matmul:12"</details>|0.221|0.2|$${\color{green}1.11\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --bia-mask=4 1536x128x64:1536x64x128-n"encoder:QK-matmul:12"</details>|12.8|10.5|$${\color{green}1.22\times}$$|
|<details><summary>matmul dt=s8:s8:f32 bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 --bia-dt=f32 --bia-mask=4 1536x128x64:1536x64x128-n"encoder:QK-matmul:12"</details>|26.7|23.4|$${\color{green}1.14\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --bia-mask=4 1536x128x128:1536x128x64-n"encoder:WV-matmul:12"</details>|8.97|7.82|$${\color{green}1.15\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --bia-mask=4 --attr-fpmath=bf16 12x128x64:12x64x128-n"encoder:QK-matmul:12"</details>|0.116|0.099|$${\color{green}1.18\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --bia-mask=4 --attr-fpmath=bf16 12x128x128:12x128x64-n"encoder:WV-matmul:12"</details>|0.0903|0.0819|$${\color{green}1.1\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --bia-mask=4 --attr-fpmath=bf16 1536x128x64:1536x64x128-n"encoder:QK-matmul:12"</details>|12.8|10.5|$${\color{green}1.22\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --bia-mask=4 --attr-fpmath=bf16 1536x128x128:1536x128x64-n"encoder:WV-matmul:12"</details>|8.96|7.84|$${\color{green}1.14\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D mb1ic64ih200iw267oc256oh200ow267kh1kw1ph0pw0</details>|1.63|2.23|$${\color{red}0.733\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D g1mb50ic3ih224oc64oh112kh7sh2ph3n"resnet-50:conv1"</details>|31.5|12|$${\color{green}2.62\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D --attr-fpmath=bf16 g1mb50ic3ih224oc64oh112kh7sh2ph3n"resnet-50:conv1"</details>|31.5|12.1|$${\color{green}2.61\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv g1mb50ic3ih224oc64oh112kh7sh2ph3n"resnet-50:conv1"</details>|33.2|12.2|$${\color{green}2.73\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --attr-fpmath=bf16 g1mb50ic3ih224oc64oh112kh7sh2ph3n"resnet-50:conv1"</details>|33.5|12.2|$${\color{green}2.75\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D mb50ic64ih56oc64oh56kh1ph0n"resnet-50:res2a-branch2a"</details>|1.22|1.4|$${\color{red}0.872\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv mb50ic64ih56oc64oh56kh1ph0n"resnet-50:res2a-branch2a"</details>|1.22|1.4|$${\color{red}0.873\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D mb50ic256ih56oc64oh56kh1ph0n"resnet-50:res2b-branch2a*2"</details>|4.94|5.95|$${\color{red}0.83\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv mb50ic256ih56oc64oh56kh1ph0n"resnet-50:res2b-branch2a*2"</details>|4.95|5.95|$${\color{red}0.833\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D g1mb50ic256ih56oc512oh28kh1sh2ph0n"resnet-50:res3a-branch1"</details>|41.2|12.1|$${\color{green}3.41\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D --attr-fpmath=bf16 g1mb50ic256ih56oc512oh28kh1sh2ph0n"resnet-50:res3a-branch1"</details>|41.2|12.1|$${\color{green}3.41\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv g1mb50ic256ih56oc512oh28kh1sh2ph0n"resnet-50:res3a-branch1"</details>|41.3|12.2|$${\color{green}3.4\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --attr-fpmath=bf16 g1mb50ic256ih56oc512oh28kh1sh2ph0n"resnet-50:res3a-branch1"</details>|41.3|12.2|$${\color{green}3.4\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D g1mb50ic256ih56oc128oh28kh1sh2ph0n"resnet-50:res3a-branch2a"</details>|7.92|3.06|$${\color{green}2.59\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D --attr-fpmath=bf16 g1mb50ic256ih56oc128oh28kh1sh2ph0n"resnet-50:res3a-branch2a"</details>|7.91|3.06|$${\color{green}2.58\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv g1mb50ic256ih56oc128oh28kh1sh2ph0n"resnet-50:res3a-branch2a"</details>|7.97|3.08|$${\color{green}2.59\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --attr-fpmath=bf16 g1mb50ic256ih56oc128oh28kh1sh2ph0n"resnet-50:res3a-branch2a"</details>|7.97|3.08|$${\color{green}2.59\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D mb50ic512ih28oc128oh28kh1ph0n"resnet-50:res3b-branch2a*3"</details>|5.06|5.69|$${\color{red}0.888\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv mb50ic512ih28oc128oh28kh1ph0n"resnet-50:res3b-branch2a*3"</details>|5.07|5.7|$${\color{red}0.889\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D g1mb50ic512ih28oc1024oh14kh1sh2ph0n"resnet-50:res4a-branch1"</details>|24.6|13.3|$${\color{green}1.86\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D --attr-fpmath=bf16 g1mb50ic512ih28oc1024oh14kh1sh2ph0n"resnet-50:res4a-branch1"</details>|24.6|13.3|$${\color{green}1.86\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv g1mb50ic512ih28oc1024oh14kh1sh2ph0n"resnet-50:res4a-branch1"</details>|24.7|13.3|$${\color{green}1.86\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --attr-fpmath=bf16 g1mb50ic512ih28oc1024oh14kh1sh2ph0n"resnet-50:res4a-branch1"</details>|24.7|13.3|$${\color{green}1.86\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D g1mb50ic512ih28oc256oh14kh1sh2ph0n"resnet-50:res4a-branch2a"</details>|6.77|3.3|$${\color{green}2.05\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D --attr-fpmath=bf16 g1mb50ic512ih28oc256oh14kh1sh2ph0n"resnet-50:res4a-branch2a"</details>|6.77|3.3|$${\color{green}2.05\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv g1mb50ic512ih28oc256oh14kh1sh2ph0n"resnet-50:res4a-branch2a"</details>|6.8|3.32|$${\color{green}2.05\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --attr-fpmath=bf16 g1mb50ic512ih28oc256oh14kh1sh2ph0n"resnet-50:res4a-branch2a"</details>|6.8|3.32|$${\color{green}2.05\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D mb50ic1024ih14oc256oh14kh1ph0n"resnet-50:res4b-branch2a*5"</details>|5.43|6.06|$${\color{red}0.895\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv mb50ic1024ih14oc256oh14kh1ph0n"resnet-50:res4b-branch2a*5"</details>|5.43|6.06|$${\color{red}0.896\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D g1mb50ic1024ih14oc2048oh7kh1sh2ph0n"resnet-50:res5a-branch1"</details>|25.4|14.8|$${\color{green}1.72\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D --attr-fpmath=bf16 g1mb50ic1024ih14oc2048oh7kh1sh2ph0n"resnet-50:res5a-branch1"</details>|25.4|14.8|$${\color{green}1.72\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv g1mb50ic1024ih14oc2048oh7kh1sh2ph0n"resnet-50:res5a-branch1"</details>|25.5|14.9|$${\color{green}1.71\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --attr-fpmath=bf16 g1mb50ic1024ih14oc2048oh7kh1sh2ph0n"resnet-50:res5a-branch1"</details>|25.5|14.9|$${\color{green}1.71\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D g1mb50ic1024ih14oc512oh7kh1sh2ph0n"resnet-50:res5a-branch2a"</details>|11|3.69|$${\color{green}2.98\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D --attr-fpmath=bf16 g1mb50ic1024ih14oc512oh7kh1sh2ph0n"resnet-50:res5a-branch2a"</details>|11|3.69|$${\color{green}2.97\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv g1mb50ic1024ih14oc512oh7kh1sh2ph0n"resnet-50:res5a-branch2a"</details>|11|3.71|$${\color{green}2.96\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --attr-fpmath=bf16 g1mb50ic1024ih14oc512oh7kh1sh2ph0n"resnet-50:res5a-branch2a"</details>|11|3.71|$${\color{green}2.96\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D mb50ic512ih7oc2048oh7kh1ph0n"resnet-50:res5a-branch2c*3"</details>|5.09|5.94|$${\color{red}0.857\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv mb50ic512ih7oc2048oh7kh1ph0n"resnet-50:res5a-branch2c*3"</details>|5.1|5.94|$${\color{red}0.858\times}$$|
|<details><summary>reorder sdt=f32 ddt=bf16</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=bf16 --stag=ab --dtag=BA4b4a 384x384</details>|0.00732|0.00439|$${\color{green}1.67\times}$$|
|<details><summary>reorder sdt=f32 ddt=bf16</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=bf16 --stag=ba --dtag=BA8b4a 384x384</details>|0.00708|0.00415|$${\color{green}1.71\times}$$|
|<details><summary>reorder sdt=f32 ddt=bf16</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=bf16 --stag=ba --dtag=BA4b4a 384x384</details>|0.00708|0.00415|$${\color{green}1.71\times}$$|
|<details><summary>reorder sdt=bf16 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=bf16 --ddt=f32 --stag=BA8b4a --dtag=ba 384x384</details>|0.00586|0.00269|$${\color{green}2.18\times}$$|
|<details><summary>reorder sdt=bf16 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=bf16 --ddt=f32 --stag=BA4b4a --dtag=ba 384x384</details>|0.00586|0.00269|$${\color{green}2.18\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=abx --dtag=abx 8x256x15x15</details>|0.00928|0.00415|$${\color{green}2.24\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=axb --dtag=axb 8x256x15x15</details>|0.0094|0.00415|$${\color{green}2.26\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=axb --dtag=aBx4b 8x256x15x15</details>|0.0122|0.00781|$${\color{green}1.56\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx4b --dtag=axb 8x256x15x15</details>|0.0132|0.00684|$${\color{green}1.93\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx4b --dtag=aBx4b 8x256x15x15</details>|0.00928|0.00415|$${\color{green}2.24\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx4b --dtag=aBx8b 8x256x15x15</details>|0.012|0.00415|$${\color{green}2.88\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx8b --dtag=aBx4b 8x256x15x15</details>|0.0117|0.00439|$${\color{green}2.67\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx8b --dtag=aBx8b 8x256x15x15</details>|0.00928|0.00415|$${\color{green}2.24\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=axb --dtag=axb 8x256x15x15</details>|0.0154|0.0127|$${\color{green}1.21\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=axb --dtag=aBx4b 8x256x15x15</details>|0.0374|0.0127|$${\color{green}2.94\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx4b --dtag=axb 8x256x15x15</details>|0.0381|0.0134|$${\color{green}2.84\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx4b --dtag=aBx4b 8x256x15x15</details>|0.0159|0.0127|$${\color{green}1.25\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx4b --dtag=aBx8b 8x256x15x15</details>|0.0383|0.0125|$${\color{green}3.08\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx8b --dtag=aBx4b 8x256x15x15</details>|0.0371|0.0127|$${\color{green}2.92\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx8b --dtag=aBx8b 8x256x15x15</details>|0.0159|0.0127|$${\color{green}1.25\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=abx --dtag=abx 8x256x15x15</details>|0.00952|0.00684|$${\color{green}1.39\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=axb --dtag=axb 8x256x15x15</details>|0.00952|0.00684|$${\color{green}1.39\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=axb --dtag=aBx4b 8x256x15x15</details>|0.0234|0.00708|$${\color{green}3.31\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx4b --dtag=axb 8x256x15x15</details>|0.0242|0.00757|$${\color{green}3.19\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx4b --dtag=aBx4b 8x256x15x15</details>|0.00952|0.00684|$${\color{green}1.39\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx4b --dtag=aBx8b 8x256x15x15</details>|0.0234|0.00708|$${\color{green}3.31\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx8b --dtag=aBx4b 8x256x15x15</details>|0.0232|0.00732|$${\color{green}3.17\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx8b --dtag=aBx8b 8x256x15x15</details>|0.00952|0.00684|$${\color{green}1.39\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=abx --dtag=abx 8x256x15x15</details>|0.00928|0.0022|$${\color{green}4.22\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=axb --dtag=axb 8x256x15x15</details>|0.00928|0.0022|$${\color{green}4.22\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=axb --dtag=aBx4b 8x256x15x15</details>|0.0117|0.00488|$${\color{green}2.4\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx4b --dtag=axb 8x256x15x15</details>|0.0122|0.00488|$${\color{green}2.5\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx4b --dtag=aBx4b 8x256x15x15</details>|0.00928|0.0022|$${\color{green}4.22\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx4b --dtag=aBx8b 8x256x15x15</details>|0.012|0.00366|$${\color{green}3.27\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx8b --dtag=aBx4b 8x256x15x15</details>|0.0117|0.00366|$${\color{green}3.2\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx8b --dtag=aBx8b 8x256x15x15</details>|0.00928|0.0022|$${\color{green}4.22\times}$$|

