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
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=ba --dtag=Ab4a 384x384|0.00464|0.00488|$${\color{red}0.95x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=ba --dtag=Ab8a 384x384|0.00439|0.00464|$${\color{red}0.947x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=axb --dtag=axb 8x256x7x7|0.00415|0.00391|$${\color{green}1.06x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx4b --dtag=aBx4b 8x256x7x7|0.00415|0.00391|$${\color{green}1.06x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx8b --dtag=abx 8x256x7x7|0.00366|0.00342|$${\color{green}1.07x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx8b --dtag=aBx8b 8x256x7x7|0.00415|0.00391|$${\color{green}1.06x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=abx --dtag=abx 8x256x7x7|0.0457|0.0491|$${\color{red}0.93x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=abx --dtag=abx 8x256x7x7|0.00464|0.00439|$${\color{green}1.06x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=axb --dtag=axb 8x256x7x7|0.00464|0.00439|$${\color{green}1.06x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx4b --dtag=aBx4b 8x256x7x7|0.00464|0.00439|$${\color{green}1.06x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx8b --dtag=axb 8x256x7x7|0.00366|0.00342|$${\color{green}1.07x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx8b --dtag=aBx8b 8x256x7x7|0.00464|0.00439|$${\color{green}1.06x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=abx --dtag=aBx8b 8x256x7x7|0.00464|0.00439|$${\color{green}1.06x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx4b --dtag=aBx8b 8x256x7x7|0.00464|0.00439|$${\color{green}1.06x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx8b --dtag=abx 8x256x7x7|0.00464|0.00439|$${\color{green}1.06x}$$|

