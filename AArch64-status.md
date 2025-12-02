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
| problem | oneDNN (v3.9) time(ms) | oneDNN (703351) time(ms) | speedup (>1 is faster) |
| :---: | :---: | :---: | :---:|
|<details><summary>reorder sdt=f32 ddt=bf16</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=bf16 --stag=ba --dtag=BA8b4a 384x384</details>|0.0083|0.00562|$${\color{green}1.48\times}$$|
|<details><summary>reorder sdt=f32 ddt=bf16</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=bf16 --stag=ba --dtag=BA4b4a 384x384</details>|0.0083|0.00537|$${\color{green}1.55\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=abx --dtag=abx 8x256x7x7</details>|0.00391|0.00244|$${\color{green}1.6\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=axb --dtag=axb 8x256x7x7</details>|0.00391|0.00244|$${\color{green}1.6\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=axb --dtag=aBx4b 8x256x7x7</details>|0.00464|0.00342|$${\color{green}1.36\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx4b --dtag=axb 8x256x7x7</details>|0.00464|0.00293|$${\color{green}1.58\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx4b --dtag=aBx4b 8x256x7x7</details>|0.00391|0.00244|$${\color{green}1.6\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx4b --dtag=aBx8b 8x256x7x7</details>|0.00439|0.00269|$${\color{green}1.64\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx8b --dtag=aBx4b 8x256x7x7</details>|0.00439|0.00269|$${\color{green}1.64\times}$$|
|<details><summary>reorder sdt=f32 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx8b --dtag=aBx8b 8x256x7x7</details>|0.00391|0.00244|$${\color{green}1.6\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=axb --dtag=axb 8x256x7x7</details>|0.0061|0.00464|$${\color{green}1.32\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=axb --dtag=aBx4b 8x256x7x7</details>|0.011|0.00562|$${\color{green}1.96\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx4b --dtag=axb 8x256x7x7</details>|0.011|0.00537|$${\color{green}2.05\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx4b --dtag=aBx4b 8x256x7x7</details>|0.0061|0.00464|$${\color{green}1.32\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx4b --dtag=aBx8b 8x256x7x7</details>|0.011|0.00488|$${\color{green}2.25\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx8b --dtag=aBx4b 8x256x7x7</details>|0.0107|0.00488|$${\color{green}2.2\times}$$|
|<details><summary>reorder sdt=f32 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx8b --dtag=aBx8b 8x256x7x7</details>|0.0061|0.00464|$${\color{green}1.32\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=abx --dtag=abx 8x256x7x7</details>|0.00439|0.00317|$${\color{green}1.38\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=axb --dtag=axb 8x256x7x7</details>|0.00439|0.00317|$${\color{green}1.38\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=axb --dtag=aBx4b 8x256x7x7</details>|0.00732|0.00366|$${\color{green}2\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx4b --dtag=axb 8x256x7x7</details>|0.00732|0.00366|$${\color{green}2\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx4b --dtag=aBx4b 8x256x7x7</details>|0.00439|0.00317|$${\color{green}1.38\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx4b --dtag=aBx8b 8x256x7x7</details>|0.00732|0.00342|$${\color{green}2.14\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx8b --dtag=aBx4b 8x256x7x7</details>|0.00708|0.00342|$${\color{green}2.07\times}$$|
|<details><summary>reorder sdt=s8 ddt=f32</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx8b --dtag=aBx8b 8x256x7x7</details>|0.00439|0.00317|$${\color{green}1.38\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=abx --dtag=abx 8x256x7x7</details>|0.00391|0.0022|$${\color{green}1.78\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=axb --dtag=axb 8x256x7x7</details>|0.00391|0.0022|$${\color{green}1.78\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=axb --dtag=aBx4b 8x256x7x7</details>|0.00464|0.00317|$${\color{green}1.46\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx4b --dtag=axb 8x256x7x7</details>|0.00464|0.00293|$${\color{green}1.58\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx4b --dtag=aBx4b 8x256x7x7</details>|0.00391|0.0022|$${\color{green}1.78\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx4b --dtag=aBx8b 8x256x7x7</details>|0.00439|0.00293|$${\color{green}1.5\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx8b --dtag=aBx4b 8x256x7x7</details>|0.00439|0.00281|$${\color{green}1.57\times}$$|
|<details><summary>reorder sdt=s8 ddt=s8</summary>--mode=P --max-ms-per-prb=300 --reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx8b --dtag=aBx8b 8x256x7x7</details>|0.00391|0.0022|$${\color{green}1.78\times}$$|

### c8g
| problem | oneDNN (v3.9) time(ms) | oneDNN (11b266) time(ms) | speedup (>1 is faster) |
| :---: | :---: | :---: | :---:|






