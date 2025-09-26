# AArch64 testing Status
## Unit test results
### c7g
:white_check_mark: unit tests passed

### c6g
:white_check_mark: unit tests passed


## Performance test results
### c7g
| problem | oneDNN (v3.9) time(ms) | oneDNN (6918d7756072566ef726aa8d543f9d58417021b5) time(ms) | speedup (>1 is faster) |
| :---: | :---: | :---: | :---:|
|--eltwise --tag=axb --alg=relu-dst --alpha=0 --beta=0 384x384|0.00269|0.00244|$${\color{green}1.1\times}$$|
|--eltwise --alg=relu --alpha=-2 --beta=0 384x384|0.00317|0.00293|$${\color{green}1.08\times}$$|
|--eltwise --tag=axb --alg=relu --alpha=-2 --beta=0 384x384|0.00317|0.00293|$${\color{green}1.08\times}$$|
|--eltwise --alg=linear --alpha=-2 --beta=3 384x384|0.00293|0.00269|$${\color{green}1.09\times}$$|
|--eltwise --tag=axb --alg=linear --alpha=-2 --beta=3 384x384|0.00293|0.00269|$${\color{green}1.09\times}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=ba --dtag=Ab4a 384x384|0.00488|0.00537|$${\color{red}0.909\times}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=abx --dtag=axb 8x256x7x7|0.00464|0.00488|$${\color{red}0.95\times}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx4b --dtag=axb 8x256x7x7|0.00464|0.00488|$${\color{red}0.95\times}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx8b --dtag=axb 8x256x7x7|0.00293|0.00317|$${\color{red}0.923\times}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx8b --dtag=aBx4b 8x256x7x7|0.00439|0.00464|$${\color{red}0.947\times}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=abx --dtag=aBx4b 8x256x7x7|0.00464|0.00488|$${\color{red}0.95\times}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx4b --dtag=axb 8x256x7x7|0.00464|0.00488|$${\color{red}0.95\times}$$|





