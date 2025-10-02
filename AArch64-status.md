# AArch64 Testing Status
## Unit test results
### c6g
| :x: | Failed Test |
| :-----------: | :------: |
| :x: | test_benchdnn_modeC_graph_f32_cpu |

### c7g
:white_check_mark: unit tests passed










## Performance test results
### c7g
| problem | oneDNN (v3.9) time(ms) | oneDNN (006c) time(ms) | speedup (>1 is faster) |
| :---: | :---: | :---: | :---:|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=ba --dtag=Ab4a 384x384</details>|0.00439|0.00464|$${\color{red}0.947\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=ba --dtag=Ab8a 384x384</details>|0.00415|0.00439|$${\color{red}0.944\times}$$|
|<details><summary>reorder sdt=f32 ddt=bf16</summary>--mode=P --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=bf16 --stag=ba --dtag=BA8b4a 384x384</details>|0.0083|0.00488|$${\color{green}1.7\times}$$|
|<details><summary>reorder sdt=f32 ddt=bf16</summary>--mode=P --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=bf16 --stag=ba --dtag=BA4b4a 384x384</details>|0.0083|0.00488|$${\color{green}1.7\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=abx --dtag=abx 8x256x7x7</details>|0.00366|0.00391|$${\color{red}0.938\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=axb --dtag=axb 8x256x7x7</details>|0.00366|0.00391|$${\color{red}0.938\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=axb --dtag=aBx4b 8x256x7x7</details>|0.00439|0.00317|$${\color{green}1.38\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx4b --dtag=axb 8x256x7x7</details>|0.00439|0.00269|$${\color{green}1.64\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx4b --dtag=aBx4b 8x256x7x7</details>|0.00366|0.00391|$${\color{red}0.938\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx4b --dtag=aBx8b 8x256x7x7</details>|0.00439|0.00244|$${\color{green}1.8\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx8b --dtag=aBx4b 8x256x7x7</details>|0.00415|0.00244|$${\color{green}1.7\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx8b --dtag=aBx8b 8x256x7x7</details>|0.00366|0.00391|$${\color{red}0.938\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=axb --dtag=aBx4b 8x256x7x7</details>|0.0107|0.00537|$${\color{green}2\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx4b --dtag=axb 8x256x7x7</details>|0.0107|0.00488|$${\color{green}2.2\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx4b --dtag=aBx8b 8x256x7x7</details>|0.0107|0.00464|$${\color{green}2.32\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx8b --dtag=aBx4b 8x256x7x7</details>|0.0107|0.00464|$${\color{green}2.32\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=axb --dtag=aBx4b 8x256x7x7</details>|0.00708|0.00342|$${\color{green}2.07\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx4b --dtag=axb 8x256x7x7</details>|0.00708|0.00342|$${\color{green}2.07\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx4b --dtag=aBx8b 8x256x7x7</details>|0.00708|0.00317|$${\color{green}2.23\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx8b --dtag=axb 8x256x7x7</details>|0.00317|0.00342|$${\color{red}0.929\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx8b --dtag=aBx4b 8x256x7x7</details>|0.00684|0.00317|$${\color{green}2.15\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=axb --dtag=aBx4b 8x256x7x7</details>|0.00439|0.00293|$${\color{green}1.5\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=axb --dtag=aBx8b 8x256x7x7</details>|0.00244|0.00269|$${\color{red}0.909\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx4b --dtag=axb 8x256x7x7</details>|0.00439|0.00269|$${\color{green}1.64\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx4b --dtag=aBx8b 8x256x7x7</details>|0.00439|0.00244|$${\color{green}1.8\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx8b --dtag=aBx4b 8x256x7x7</details>|0.00415|0.00244|$${\color{green}1.7\times}$$|


