# AArch64 Status
## Unit test results
### c6g
| :x: | Failed Test |
| :-----------: | :------: |
| :x: | test_benchdnn_modeC_binary_all_cpu |
| :x: | test_benchdnn_modeC_binary_float16_cpu |


## Performance test results
### c7g
| problem | base time(ms) | new time(ms) | speedup |
| :---: | :---: | :---: | :---:|
|--matmul --dt=s8:s8:f32 12x128x128:12x128x64-n"encoder:WV-matmul:12"|0.00952|0.00903|$${\color{green}1.05x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=ba --dtag=Ab4a 384x384|0.00464|0.00488|$${\color{red}0.95x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=ba --dtag=Ab8a 384x384|0.00415|0.00439|$${\color{red}0.944x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=abx --dtag=axb 8x256x7x7|0.00439|0.00464|$${\color{red}0.947x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=abx --dtag=aBx4b 8x256x7x7|0.00439|0.00464|$${\color{red}0.947x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=axb --dtag=aBx8b 8x256x7x7|0.00269|0.00293|$${\color{red}0.917x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx4b --dtag=abx 8x256x7x7|0.00439|0.00464|$${\color{red}0.947x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx8b --dtag=axb 8x256x7x7|0.00269|0.00293|$${\color{red}0.917x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx8b --dtag=aBx4b 8x256x7x7|0.00415|0.00439|$${\color{red}0.944x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=abx --dtag=abx 8x256x7x7|0.0452|0.0491|$${\color{red}0.92x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx8b --dtag=axb 8x256x7x7|0.00488|0.00537|$${\color{red}0.909x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=axb --dtag=aBx8b 8x256x7x7|0.00317|0.00342|$${\color{red}0.929x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=abx --dtag=abx 8x256x7x7|0.00366|0.00391|$${\color{red}0.938x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=abx --dtag=axb 8x256x7x7|0.00439|0.00464|$${\color{red}0.947x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=abx --dtag=aBx4b 8x256x7x7|0.00439|0.00464|$${\color{red}0.947x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=axb --dtag=aBx4b 8x256x7x7|0.00439|0.00464|$${\color{red}0.947x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx4b --dtag=abx 8x256x7x7|0.00439|0.00464|$${\color{red}0.947x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx4b --dtag=axb 8x256x7x7|0.00439|0.00464|$${\color{red}0.947x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx4b --dtag=aBx4b 8x256x7x7|0.00366|0.00391|$${\color{red}0.938x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx8b --dtag=axb 8x256x7x7|0.00269|0.00293|$${\color{red}0.917x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx8b --dtag=aBx8b 8x256x7x7|0.00366|0.00391|$${\color{red}0.938x}$$|

