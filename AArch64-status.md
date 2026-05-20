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

| problem | oneDNN (v3.11) time(ms) | oneDNN (9a7e1a) time(ms) | speedup (>1 is faster) |
| :---: | :---: | :---: | :---:|
|<details><summary>eltwise alg=gelu-erf</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=gelu-erf --alpha=0 --beta=0 1536x384</details>|0.0608|0.0334|$${\color{green}1.82\times}$$|
|<details><summary>eltwise dt=bf16 alg=gelu-erf</summary>--mode=P --max-ms-per-prb=300 --eltwise --dt=bf16 --alg=gelu-erf --alpha=0 --beta=0 1536x384</details>|0.0657|0.0464|$${\color{green}1.42\times}$$|
|<details><summary>eltwise alg=exp</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=exp --alpha=0 --beta=0 384x384</details>|0.0103|0.00696|$${\color{green}1.47\times}$$|
|<details><summary>eltwise alg=exp-dst</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=exp-dst --alpha=0 --beta=0 384x384</details>|0.0103|0.00684|$${\color{green}1.5\times}$$|
|<details><summary>eltwise alg=gelu-erf</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=gelu-erf --alpha=0 --beta=0 384x384</details>|0.0166|0.00977|$${\color{green}1.7\times}$$|
|<details><summary>eltwise alg=gelu-tanh</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=gelu-tanh --alpha=0 --beta=0 384x384</details>|0.0181|0.0134|$${\color{green}1.35\times}$$|
|<details><summary>eltwise alg=relu-dst</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=relu-dst --alpha=0 --beta=0 384x384</details>|0.00244|0.00269|$${\color{red}0.909\times}$$|
|<details><summary>eltwise alg=tanh</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=tanh --alpha=0 --beta=0 384x384</details>|0.0137|0.0103|$${\color{green}1.33\times}$$|
|<details><summary>eltwise alg=tanh-dst</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=tanh-dst --alpha=0 --beta=0 384x384</details>|0.0137|0.0103|$${\color{green}1.33\times}$$|
|<details><summary>eltwise alg=exp</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=exp --alpha=0 --beta=0 384x384</details>|0.0103|0.00684|$${\color{green}1.5\times}$$|
|<details><summary>eltwise alg=exp-dst</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=exp-dst --alpha=0 --beta=0 384x384</details>|0.0103|0.00684|$${\color{green}1.5\times}$$|
|<details><summary>eltwise alg=gelu-erf</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=gelu-erf --alpha=0 --beta=0 384x384</details>|0.0166|0.00977|$${\color{green}1.7\times}$$|
|<details><summary>eltwise alg=gelu-tanh</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=gelu-tanh --alpha=0 --beta=0 384x384</details>|0.0181|0.0134|$${\color{green}1.35\times}$$|
|<details><summary>eltwise alg=relu-dst</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=relu-dst --alpha=0 --beta=0 384x384</details>|0.00244|0.00269|$${\color{red}0.909\times}$$|
|<details><summary>eltwise alg=tanh</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=tanh --alpha=0 --beta=0 384x384</details>|0.0137|0.0103|$${\color{green}1.33\times}$$|
|<details><summary>eltwise alg=tanh-dst</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=tanh-dst --alpha=0 --beta=0 384x384</details>|0.0137|0.0103|$${\color{green}1.33\times}$$|
|<details><summary>eltwise alg=elu</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=elu --alpha=-2 --beta=0 384x384</details>|0.0107|0.00757|$${\color{green}1.42\times}$$|
|<details><summary>eltwise alg=swish</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=swish --alpha=-2 --beta=0 384x384</details>|0.0181|0.00977|$${\color{green}1.85\times}$$|
|<details><summary>eltwise alg=elu</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=elu --alpha=-2 --beta=0 384x384</details>|0.0107|0.00757|$${\color{green}1.42\times}$$|
|<details><summary>eltwise alg=swish</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=swish --alpha=-2 --beta=0 384x384</details>|0.0181|0.00977|$${\color{green}1.85\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=abx --dtag=abx 8x256x15x15</details>|0.00269|0.00391|$${\color{red}0.688\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=axb --dtag=axb 8x256x15x15</details>|0.00269|0.00391|$${\color{red}0.688\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx4b --dtag=aBx4b 8x256x15x15</details>|0.00269|0.00391|$${\color{red}0.688\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx8b --dtag=aBx8b 8x256x15x15</details>|0.00269|0.00391|$${\color{red}0.688\times}$$|

### c8g

| problem | oneDNN (v3.11) time(ms) | oneDNN (9a7e1a) time(ms) | speedup (>1 is faster) |
| :---: | :---: | :---: | :---:|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 112x2048:2048x1000-n"resnet:ip1*1"</details>|2.02|0.46|$${\color{green}4.39\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 64x2048:2048x1000-n"resnet-sparse:ip1*1"</details>|0.875|0.263|$${\color{green}3.32\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --bia-mask=4 12x128x64:12x64x128-n"encoder:QK-matmul:12"</details>|0.102|0.0254|$${\color{green}4.01\times}$$|
|<details><summary>matmul dt=s8:s8:f32 bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 --bia-dt=f32 --bia-mask=4 12x128x64:12x64x128-n"encoder:QK-matmul:12"</details>|0.229|0.00952|$${\color{green}24.1\times}$$|
|<details><summary>matmul dt=s8:s8:f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 12x128x64:12x64x128-n"encoder:QK-matmul:12"</details>|0.225|0.00928|$${\color{green}24.3\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --bia-mask=4 12x128x128:12x128x64-n"encoder:WV-matmul:12"</details>|0.0834|0.0264|$${\color{green}3.16\times}$$|
|<details><summary>matmul dt=s8:s8:f32 bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 --bia-dt=f32 --bia-mask=4 12x128x128:12x128x64-n"encoder:WV-matmul:12"</details>|0.201|0.00879|$${\color{green}22.9\times}$$|
|<details><summary>matmul dt=s8:s8:f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 12x128x128:12x128x64-n"encoder:WV-matmul:12"</details>|0.199|0.00879|$${\color{green}22.6\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --bia-mask=4 1536x128x64:1536x64x128-n"encoder:QK-matmul:12"</details>|11|3.24|$${\color{green}3.4\times}$$|
|<details><summary>matmul dt=s8:s8:f32 bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 --bia-dt=f32 --bia-mask=4 1536x128x64:1536x64x128-n"encoder:QK-matmul:12"</details>|24|0.977|$${\color{green}24.6\times}$$|
|<details><summary>matmul dt=s8:s8:f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 1536x128x64:1536x64x128-n"encoder:QK-matmul:12"</details>|23.5|0.96|$${\color{green}24.5\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --bia-mask=4 1536x128x128:1536x128x64-n"encoder:WV-matmul:12"</details>|8.06|3.25|$${\color{green}2.48\times}$$|
|<details><summary>matmul dt=s8:s8:f32 bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 --bia-dt=f32 --bia-mask=4 1536x128x128:1536x128x64-n"encoder:WV-matmul:12"</details>|20.1|0.729|$${\color{green}27.5\times}$$|
|<details><summary>matmul dt=s8:s8:f32</summary>--mode=P --max-ms-per-prb=300 --matmul --dt=s8:s8:f32 1536x128x128:1536x128x64-n"encoder:WV-matmul:12"</details>|19.7|0.715|$${\color{green}27.6\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --attr-fpmath=bf16 112x2048:2048x1000-n"resnet:ip1*1"</details>|2.02|0.46|$${\color{green}4.38\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --attr-fpmath=bf16 64x2048:2048x1000-n"resnet-sparse:ip1*1"</details>|0.875|0.263|$${\color{green}3.32\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --bia-mask=4 --attr-fpmath=bf16 12x128x64:12x64x128-n"encoder:QK-matmul:12"</details>|0.103|0.0254|$${\color{green}4.07\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --bia-mask=4 --attr-fpmath=bf16 12x128x128:12x128x64-n"encoder:WV-matmul:12"</details>|0.0833|0.0264|$${\color{green}3.16\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --bia-mask=4 --attr-fpmath=bf16 1536x128x64:1536x64x128-n"encoder:QK-matmul:12"</details>|11.1|3.24|$${\color{green}3.42\times}$$|
|<details><summary>matmul bia-dt=f32</summary>--mode=P --max-ms-per-prb=300 --matmul --bia-dt=f32 --bia-mask=4 --attr-fpmath=bf16 1536x128x128:1536x128x64-n"encoder:WV-matmul:12"</details>|8.07|3.24|$${\color{green}2.49\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D g1mb50ic256ih56oc512oh28kh1sh2ph0n"resnet-50:res3a-branch1"</details>|12.1|10.7|$${\color{green}1.13\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D --attr-fpmath=bf16 g1mb50ic256ih56oc512oh28kh1sh2ph0n"resnet-50:res3a-branch1"</details>|12.1|10.7|$${\color{green}1.13\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv g1mb50ic256ih56oc512oh28kh1sh2ph0n"resnet-50:res3a-branch1"</details>|12.2|10.8|$${\color{green}1.13\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --attr-fpmath=bf16 g1mb50ic256ih56oc512oh28kh1sh2ph0n"resnet-50:res3a-branch1"</details>|12.2|10.8|$${\color{green}1.13\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D g1mb50ic256ih56oc128oh28kh1sh2ph0n"resnet-50:res3a-branch2a"</details>|3.06|2.7|$${\color{green}1.13\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D --attr-fpmath=bf16 g1mb50ic256ih56oc128oh28kh1sh2ph0n"resnet-50:res3a-branch2a"</details>|3.06|2.7|$${\color{green}1.14\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv g1mb50ic256ih56oc128oh28kh1sh2ph0n"resnet-50:res3a-branch2a"</details>|3.08|2.72|$${\color{green}1.13\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --attr-fpmath=bf16 g1mb50ic256ih56oc128oh28kh1sh2ph0n"resnet-50:res3a-branch2a"</details>|3.09|2.72|$${\color{green}1.13\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D g1mb50ic512ih28oc1024oh14kh1sh2ph0n"resnet-50:res4a-branch1"</details>|13.3|11.2|$${\color{green}1.18\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D --attr-fpmath=bf16 g1mb50ic512ih28oc1024oh14kh1sh2ph0n"resnet-50:res4a-branch1"</details>|13.3|11.2|$${\color{green}1.18\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv g1mb50ic512ih28oc1024oh14kh1sh2ph0n"resnet-50:res4a-branch1"</details>|13.3|11.3|$${\color{green}1.18\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --attr-fpmath=bf16 g1mb50ic512ih28oc1024oh14kh1sh2ph0n"resnet-50:res4a-branch1"</details>|13.3|11.3|$${\color{green}1.18\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D g1mb50ic512ih28oc256oh14kh1sh2ph0n"resnet-50:res4a-branch2a"</details>|3.31|2.78|$${\color{green}1.19\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D --attr-fpmath=bf16 g1mb50ic512ih28oc256oh14kh1sh2ph0n"resnet-50:res4a-branch2a"</details>|3.31|2.78|$${\color{green}1.19\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv g1mb50ic512ih28oc256oh14kh1sh2ph0n"resnet-50:res4a-branch2a"</details>|3.33|2.8|$${\color{green}1.19\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --attr-fpmath=bf16 g1mb50ic512ih28oc256oh14kh1sh2ph0n"resnet-50:res4a-branch2a"</details>|3.33|2.8|$${\color{green}1.19\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D g1mb50ic1024ih14oc2048oh7kh1sh2ph0n"resnet-50:res5a-branch1"</details>|14.8|12.5|$${\color{green}1.18\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D --attr-fpmath=bf16 g1mb50ic1024ih14oc2048oh7kh1sh2ph0n"resnet-50:res5a-branch1"</details>|14.8|12.5|$${\color{green}1.18\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv g1mb50ic1024ih14oc2048oh7kh1sh2ph0n"resnet-50:res5a-branch1"</details>|14.9|12.6|$${\color{green}1.18\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --attr-fpmath=bf16 g1mb50ic1024ih14oc2048oh7kh1sh2ph0n"resnet-50:res5a-branch1"</details>|14.9|12.6|$${\color{green}1.18\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D g1mb50ic1024ih14oc512oh7kh1sh2ph0n"resnet-50:res5a-branch2a"</details>|3.69|3.13|$${\color{green}1.18\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --dir=FWD-D --attr-fpmath=bf16 g1mb50ic1024ih14oc512oh7kh1sh2ph0n"resnet-50:res5a-branch2a"</details>|3.69|3.13|$${\color{green}1.18\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv g1mb50ic1024ih14oc512oh7kh1sh2ph0n"resnet-50:res5a-branch2a"</details>|3.72|3.16|$${\color{green}1.18\times}$$|
|<details><summary>conv</summary>--mode=P --max-ms-per-prb=300 --conv --attr-fpmath=bf16 g1mb50ic1024ih14oc512oh7kh1sh2ph0n"resnet-50:res5a-branch2a"</details>|3.72|3.16|$${\color{green}1.18\times}$$|
|<details><summary>eltwise alg=gelu-erf</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=gelu-erf --alpha=0 --beta=0 1536x384</details>|0.105|0.0339|$${\color{green}3.11\times}$$|
|<details><summary>eltwise dt=bf16 alg=gelu-erf</summary>--mode=P --max-ms-per-prb=300 --eltwise --dt=bf16 --alg=gelu-erf --alpha=0 --beta=0 1536x384</details>|0.117|0.0789|$${\color{green}1.49\times}$$|
|<details><summary>eltwise alg=gelu-erf</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=gelu-erf --alpha=0 --beta=0 384x384</details>|0.0276|0.00977|$${\color{green}2.83\times}$$|
|<details><summary>eltwise alg=gelu-tanh</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=gelu-tanh --alpha=0 --beta=0 384x384</details>|0.0251|0.0186|$${\color{green}1.36\times}$$|
|<details><summary>eltwise alg=tanh</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=tanh --alpha=0 --beta=0 384x384</details>|0.0225|0.0137|$${\color{green}1.64\times}$$|
|<details><summary>eltwise alg=tanh-dst</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=tanh-dst --alpha=0 --beta=0 384x384</details>|0.0225|0.0137|$${\color{green}1.64\times}$$|
|<details><summary>eltwise alg=gelu-erf</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=gelu-erf --alpha=0 --beta=0 384x384</details>|0.0276|0.00977|$${\color{green}2.83\times}$$|
|<details><summary>eltwise alg=gelu-tanh</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=gelu-tanh --alpha=0 --beta=0 384x384</details>|0.0251|0.0186|$${\color{green}1.36\times}$$|
|<details><summary>eltwise alg=tanh</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=tanh --alpha=0 --beta=0 384x384</details>|0.0225|0.0137|$${\color{green}1.64\times}$$|
|<details><summary>eltwise alg=tanh-dst</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=tanh-dst --alpha=0 --beta=0 384x384</details>|0.0225|0.0137|$${\color{green}1.64\times}$$|
|<details><summary>eltwise alg=elu</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=elu --alpha=-2 --beta=0 384x384</details>|0.0103|0.00928|$${\color{green}1.11\times}$$|
|<details><summary>eltwise alg=swish</summary>--mode=P --max-ms-per-prb=300 --eltwise --alg=swish --alpha=-2 --beta=0 384x384</details>|0.0266|0.0132|$${\color{green}2.02\times}$$|
|<details><summary>eltwise alg=elu</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=elu --alpha=-2 --beta=0 384x384</details>|0.0103|0.00928|$${\color{green}1.11\times}$$|
|<details><summary>eltwise alg=swish</summary>--mode=P --max-ms-per-prb=300 --eltwise --tag=axb --alg=swish --alpha=-2 --beta=0 384x384</details>|0.0266|0.0132|$${\color{green}2.02\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=abx --dtag=abx 8x256x15x15</details>|0.0798|0.0933|$${\color{red}0.856\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=abx --dtag=abx 8x256x15x15</details>|0.0022|0.00342|$${\color{red}0.643\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=axb --dtag=axb 8x256x15x15</details>|0.0022|0.00342|$${\color{red}0.643\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx4b --dtag=aBx4b 8x256x15x15</details>|0.0022|0.00342|$${\color{red}0.643\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx8b --dtag=aBx8b 8x256x15x15</details>|0.0022|0.00342|$${\color{red}0.643\times}$$|