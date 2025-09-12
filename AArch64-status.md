# AArch64 CI Status
## Unit test results
### c6g
:white_check_mark: unit tests passed


## Performance test results
### c7g
| problem | base time(ms) | new time(ms) | speedup |
| :---: | :---: | :---: | :---:|
|--matmul --stag=ab --dtag=ab --attr-post-ops=sum 1500x1536:1536x384|2.01|2|$${\color{white}1x}$$|
|--matmul --stag=ab --dtag=ab --attr-post-ops=sum --attr-fpmath=bf16 1500x1536:1536x384|0.584|0.582|$${\color{white}1x}$$|
|--matmul --bia-dt=f32 112x2048:2048x1000-n"resnet:ip1*1"|0.5|0.501|$${\color{white}0.999x}$$|
|--matmul 112x2048:2048x1000-n"resnet:ip1*1"|0.521|0.522|$${\color{white}0.999x}$$|
|--matmul --dt=s8:s8:f32 --bia-dt=f32 112x2048:2048x1000-n"resnet:ip1*1"|0.224|0.22|$${\color{white}1.02x}$$|
|--matmul --dt=s8:s8:f32 112x2048:2048x1000-n"resnet:ip1*1"|0.225|0.221|$${\color{white}1.02x}$$|
|--matmul --bia-dt=f32 64x2048:2048x1000-n"resnet-sparse:ip1*1"|0.289|0.289|$${\color{white}1x}$$|
|--matmul 64x2048:2048x1000-n"resnet-sparse:ip1*1"|0.302|0.302|$${\color{white}1x}$$|
|--matmul --dt=s8:s8:f32 --bia-dt=f32 64x2048:2048x1000-n"resnet-sparse:ip1*1"|0.19|0.188|$${\color{white}1.01x}$$|
|--matmul --dt=s8:s8:f32 64x2048:2048x1000-n"resnet-sparse:ip1*1"|0.189|0.186|$${\color{white}1.02x}$$|
|--matmul --bia-dt=f32 --bia-mask=4 12x128x64:12x64x128-n"encoder:QK-matmul:12"|0.0295|0.0298|$${\color{white}0.992x}$$|
|--matmul 12x128x64:12x64x128-n"encoder:QK-matmul:12"|0.0369|0.0369|$${\color{white}1x}$$|
|--matmul --dt=s8:s8:f32 --bia-dt=f32 --bia-mask=4 12x128x64:12x64x128-n"encoder:QK-matmul:12"|0.00977|0.00977|$${\color{white}1x}$$|
|--matmul --dt=s8:s8:f32 12x128x64:12x64x128-n"encoder:QK-matmul:12"|0.00952|0.00952|$${\color{white}1x}$$|
|--matmul --bia-dt=f32 --bia-mask=4 12x128x128:12x128x64-n"encoder:WV-matmul:12"|0.0291|0.0293|$${\color{white}0.992x}$$|
|--matmul 12x128x128:12x128x64-n"encoder:WV-matmul:12"|0.0342|0.0337|$${\color{white}1.01x}$$|
|--matmul --dt=s8:s8:f32 --bia-dt=f32 --bia-mask=4 12x128x128:12x128x64-n"encoder:WV-matmul:12"|0.00928|0.00928|$${\color{white}1x}$$|
|--matmul --dt=s8:s8:f32 12x128x128:12x128x64-n"encoder:WV-matmul:12"|0.00928|0.00903|$${\color{white}1.03x}$$|
|--matmul --bia-dt=f32 --bia-mask=4 1536x128x64:1536x64x128-n"encoder:QK-matmul:12"|3.65|3.64|$${\color{white}1x}$$|
|--matmul 1536x128x64:1536x64x128-n"encoder:QK-matmul:12"|3.62|3.62|$${\color{white}1x}$$|
|--matmul --dt=s8:s8:f32 --bia-dt=f32 --bia-mask=4 1536x128x64:1536x64x128-n"encoder:QK-matmul:12"|1.38|1.38|$${\color{white}1x}$$|
|--matmul --dt=s8:s8:f32 1536x128x64:1536x64x128-n"encoder:QK-matmul:12"|1.36|1.36|$${\color{white}1x}$$|
|--matmul --bia-dt=f32 --bia-mask=4 1536x128x128:1536x128x64-n"encoder:WV-matmul:12"|3.84|3.82|$${\color{white}1x}$$|
|--matmul 1536x128x128:1536x128x64-n"encoder:WV-matmul:12"|3.73|3.72|$${\color{white}1x}$$|
|--matmul --dt=s8:s8:f32 --bia-dt=f32 --bia-mask=4 1536x128x128:1536x128x64-n"encoder:WV-matmul:12"|0.843|0.844|$${\color{white}0.998x}$$|
|--matmul --dt=s8:s8:f32 1536x128x128:1536x128x64-n"encoder:WV-matmul:12"|0.828|0.826|$${\color{white}1x}$$|
|--matmul --bia-dt=f32 --attr-fpmath=bf16 112x2048:2048x1000-n"resnet:ip1*1"|0.501|0.499|$${\color{white}1x}$$|
|--matmul --attr-fpmath=bf16 112x2048:2048x1000-n"resnet:ip1*1"|0.23|0.229|$${\color{white}1x}$$|
|--matmul --bia-dt=f32 --attr-fpmath=bf16 64x2048:2048x1000-n"resnet-sparse:ip1*1"|0.29|0.29|$${\color{white}1x}$$|
|--matmul --attr-fpmath=bf16 64x2048:2048x1000-n"resnet-sparse:ip1*1"|0.134|0.134|$${\color{white}1.01x}$$|
|--matmul --bia-dt=f32 --bia-mask=4 --attr-fpmath=bf16 12x128x64:12x64x128-n"encoder:QK-matmul:12"|0.0298|0.0295|$${\color{white}1.01x}$$|
|--matmul --attr-fpmath=bf16 12x128x64:12x64x128-n"encoder:QK-matmul:12"|0.0178|0.0181|$${\color{white}0.986x}$$|
|--matmul --bia-dt=f32 --bia-mask=4 --attr-fpmath=bf16 12x128x128:12x128x64-n"encoder:WV-matmul:12"|0.0293|0.0293|$${\color{white}1x}$$|
|--matmul --attr-fpmath=bf16 12x128x128:12x128x64-n"encoder:WV-matmul:12"|0.0186|0.0181|$${\color{white}1.03x}$$|
|--matmul --bia-dt=f32 --bia-mask=4 --attr-fpmath=bf16 1536x128x64:1536x64x128-n"encoder:QK-matmul:12"|3.65|3.64|$${\color{white}1x}$$|
|--matmul --attr-fpmath=bf16 1536x128x64:1536x64x128-n"encoder:QK-matmul:12"|1.54|1.54|$${\color{white}1x}$$|
|--matmul --bia-dt=f32 --bia-mask=4 --attr-fpmath=bf16 1536x128x128:1536x128x64-n"encoder:WV-matmul:12"|3.84|3.82|$${\color{white}1x}$$|
|--matmul --attr-fpmath=bf16 1536x128x128:1536x128x64-n"encoder:WV-matmul:12"|1.94|1.93|$${\color{white}1x}$$|
|--matmul --dt=f16:f16:f16 112x2048:2048x1000-n"resnet:ip1*1"|0.517|0.517|$${\color{white}1x}$$|
|--matmul --dt=f16:f16:f16 64x2048:2048x1000-n"resnet-sparse:ip1*1"|0.298|0.299|$${\color{white}0.998x}$$|
|--matmul --dt=f16:f16:f16 12x128x64:12x64x128-n"encoder:QK-matmul:12"|0.0356|0.0354|$${\color{white}1.01x}$$|
|--matmul --dt=f16:f16:f16 12x128x128:12x128x64-n"encoder:WV-matmul:12"|0.0347|0.0349|$${\color{white}0.993x}$$|
|--matmul --dt=f16:f16:f16 1536x128x64:1536x64x128-n"encoder:QK-matmul:12"|3.65|3.64|$${\color{white}1x}$$|
|--matmul --dt=f16:f16:f16 1536x128x128:1536x128x64-n"encoder:WV-matmul:12"|3.6|3.6|$${\color{white}1x}$$|
|--conv --dir=FWD-D mb1ic64ih200iw267oc256oh200ow267kh1kw1ph0pw0|2.06|2.06|$${\color{white}1x}$$|
|--conv --dir=FWD-D --attr-fpmath=bf16 mb1ic64ih200iw267oc256oh200ow267kh1kw1ph0pw0|0.775|0.775|$${\color{white}1x}$$|
|--conv --dir=FWD-D --alg=auto mb50ic64ih56oc64oh56kh3ph1n"resnet-50:res2a-branch2b*3"|5.19|5.2|$${\color{white}0.998x}$$|
|--conv --dir=FWD-D g1mb50ic3ih224oc64oh112kh7sh2ph3n"resnet-50:conv1"|12.2|12.2|$${\color{white}1x}$$|
|--conv --dir=FWD-D --attr-fpmath=bf16 g1mb50ic3ih224oc64oh112kh7sh2ph3n"resnet-50:conv1"|12.3|12.3|$${\color{white}1x}$$|
|--conv g1mb50ic3ih224oc64oh112kh7sh2ph3n"resnet-50:conv1"|12.3|12.3|$${\color{white}0.999x}$$|
|--conv --attr-fpmath=bf16 g1mb50ic3ih224oc64oh112kh7sh2ph3n"resnet-50:conv1"|12.4|12.4|$${\color{white}1x}$$|
|--conv --dir=FWD-D mb50ic64ih56oc256oh56kh1ph0n"resnet-50:res2a-branch1*4"|5.55|5.55|$${\color{white}1x}$$|
|--conv --dir=FWD-D --attr-fpmath=bf16 mb50ic64ih56oc256oh56kh1ph0n"resnet-50:res2a-branch1*4"|2.3|2.3|$${\color{white}1x}$$|
|--conv mb50ic64ih56oc256oh56kh1ph0n"resnet-50:res2a-branch1*4"|5.57|5.57|$${\color{white}1x}$$|
|--conv --attr-fpmath=bf16 mb50ic64ih56oc256oh56kh1ph0n"resnet-50:res2a-branch1*4"|2.36|2.36|$${\color{white}1x}$$|
|--conv --dir=FWD-D mb50ic64ih56oc64oh56kh1ph0n"resnet-50:res2a-branch2a"|1.38|1.38|$${\color{white}0.999x}$$|
|--conv --dir=FWD-D --attr-fpmath=bf16 mb50ic64ih56oc64oh56kh1ph0n"resnet-50:res2a-branch2a"|0.667|0.666|$${\color{white}1x}$$|
|--conv mb50ic64ih56oc64oh56kh1ph0n"resnet-50:res2a-branch2a"|1.38|1.39|$${\color{white}0.998x}$$|
|--conv --attr-fpmath=bf16 mb50ic64ih56oc64oh56kh1ph0n"resnet-50:res2a-branch2a"|0.748|0.75|$${\color{white}0.997x}$$|
|--conv --dir=FWD-D mb50ic64ih56oc64oh56kh3ph1n"resnet-50:res2a-branch2b*3"|12.2|12.2|$${\color{white}1x}$$|
|--conv --dir=FWD-D --attr-fpmath=bf16 mb50ic64ih56oc64oh56kh3ph1n"resnet-50:res2a-branch2b*3"|10.4|10.8|$${\color{white}0.964x}$$|
|--conv mb50ic64ih56oc64oh56kh3ph1n"resnet-50:res2a-branch2b*3"|12.2|12.2|$${\color{white}1x}$$|
|--conv --attr-fpmath=bf16 mb50ic64ih56oc64oh56kh3ph1n"resnet-50:res2a-branch2b*3"|10.4|10.8|$${\color{white}0.964x}$$|
|--conv --dir=FWD-D mb50ic256ih56oc64oh56kh1ph0n"resnet-50:res2b-branch2a*2"|5.69|5.69|$${\color{white}1x}$$|
|--conv --dir=FWD-D --attr-fpmath=bf16 mb50ic256ih56oc64oh56kh1ph0n"resnet-50:res2b-branch2a*2"|2.92|2.94|$${\color{white}0.995x}$$|
|--conv mb50ic256ih56oc64oh56kh1ph0n"resnet-50:res2b-branch2a*2"|5.69|5.69|$${\color{white}1x}$$|
|--conv --attr-fpmath=bf16 mb50ic256ih56oc64oh56kh1ph0n"resnet-50:res2b-branch2a*2"|2.94|2.93|$${\color{white}1x}$$|
|--conv --dir=FWD-D g1mb50ic256ih56oc512oh28kh1sh2ph0n"resnet-50:res3a-branch1"|11.1|11.1|$${\color{white}0.999x}$$|
|--conv --dir=FWD-D --attr-fpmath=bf16 g1mb50ic256ih56oc512oh28kh1sh2ph0n"resnet-50:res3a-branch1"|11.1|11.1|$${\color{white}0.999x}$$|
|--conv g1mb50ic256ih56oc512oh28kh1sh2ph0n"resnet-50:res3a-branch1"|11.1|11.2|$${\color{white}0.999x}$$|
|--conv --attr-fpmath=bf16 g1mb50ic256ih56oc512oh28kh1sh2ph0n"resnet-50:res3a-branch1"|11.2|11.1|$${\color{white}1x}$$|
|--conv --dir=FWD-D g1mb50ic256ih56oc128oh28kh1sh2ph0n"resnet-50:res3a-branch2a"|2.82|2.82|$${\color{white}0.998x}$$|
|--conv --dir=FWD-D --attr-fpmath=bf16 g1mb50ic256ih56oc128oh28kh1sh2ph0n"resnet-50:res3a-branch2a"|2.82|2.82|$${\color{white}1x}$$|
|--conv g1mb50ic256ih56oc128oh28kh1sh2ph0n"resnet-50:res3a-branch2a"|2.84|2.85|$${\color{white}0.997x}$$|
|--conv --attr-fpmath=bf16 g1mb50ic256ih56oc128oh28kh1sh2ph0n"resnet-50:res3a-branch2a"|2.84|2.85|$${\color{white}0.997x}$$|
|--conv --dir=FWD-D mb50ic128ih28oc128oh28kh3ph1n"resnet-50:res3a-branch2b*4"|12|12|$${\color{white}1x}$$|
|--conv --dir=FWD-D --attr-fpmath=bf16 mb50ic128ih28oc128oh28kh3ph1n"resnet-50:res3a-branch2b*4"|7.63|7.72|$${\color{white}0.988x}$$|
|--conv mb50ic128ih28oc128oh28kh3ph1n"resnet-50:res3a-branch2b*4"|12|12|$${\color{white}1x}$$|
|--conv --attr-fpmath=bf16 mb50ic128ih28oc128oh28kh3ph1n"resnet-50:res3a-branch2b*4"|7.65|7.74|$${\color{white}0.988x}$$|
|--conv --dir=FWD-D mb50ic128ih28oc512oh28kh1ph0n"resnet-50:res3a-branch2c*4"|5.58|5.58|$${\color{white}1x}$$|
|--conv --dir=FWD-D --attr-fpmath=bf16 mb50ic128ih28oc512oh28kh1ph0n"resnet-50:res3a-branch2c*4"|2.21|2.21|$${\color{white}0.999x}$$|
|--conv mb50ic128ih28oc512oh28kh1ph0n"resnet-50:res3a-branch2c*4"|5.56|5.56|$${\color{white}1x}$$|
|--conv --attr-fpmath=bf16 mb50ic128ih28oc512oh28kh1ph0n"resnet-50:res3a-branch2c*4"|2.22|2.22|$${\color{white}0.998x}$$|
|--conv --dir=FWD-D mb50ic512ih28oc128oh28kh1ph0n"resnet-50:res3b-branch2a*3"|5.66|5.66|$${\color{white}1x}$$|
|--conv --dir=FWD-D --attr-fpmath=bf16 mb50ic512ih28oc128oh28kh1ph0n"resnet-50:res3b-branch2a*3"|2.42|2.41|$${\color{white}1x}$$|
|--conv mb50ic512ih28oc128oh28kh1ph0n"resnet-50:res3b-branch2a*3"|5.65|5.66|$${\color{white}1x}$$|
|--conv --attr-fpmath=bf16 mb50ic512ih28oc128oh28kh1ph0n"resnet-50:res3b-branch2a*3"|2.41|2.43|$${\color{white}0.993x}$$|
|--conv --dir=FWD-D g1mb50ic512ih28oc1024oh14kh1sh2ph0n"resnet-50:res4a-branch1"|11.3|11.4|$${\color{white}0.998x}$$|
|--conv --dir=FWD-D --attr-fpmath=bf16 g1mb50ic512ih28oc1024oh14kh1sh2ph0n"resnet-50:res4a-branch1"|11.3|11.3|$${\color{white}0.998x}$$|
|--conv g1mb50ic512ih28oc1024oh14kh1sh2ph0n"resnet-50:res4a-branch1"|11.4|11.4|$${\color{white}0.997x}$$|
|--conv --attr-fpmath=bf16 g1mb50ic512ih28oc1024oh14kh1sh2ph0n"resnet-50:res4a-branch1"|11.4|11.4|$${\color{white}0.997x}$$|
|--conv --dir=FWD-D g1mb50ic512ih28oc256oh14kh1sh2ph0n"resnet-50:res4a-branch2a"|2.85|2.84|$${\color{white}1x}$$|
|--conv --dir=FWD-D --attr-fpmath=bf16 g1mb50ic512ih28oc256oh14kh1sh2ph0n"resnet-50:res4a-branch2a"|2.85|2.84|$${\color{white}1x}$$|
|--conv g1mb50ic512ih28oc256oh14kh1sh2ph0n"resnet-50:res4a-branch2a"|2.87|2.86|$${\color{white}1x}$$|
|--conv --attr-fpmath=bf16 g1mb50ic512ih28oc256oh14kh1sh2ph0n"resnet-50:res4a-branch2a"|2.87|2.87|$${\color{white}1x}$$|
|--conv --dir=FWD-D mb50ic256ih14oc256oh14kh3ph1n"resnet-50:res4a-branch2b*6"|11.5|11.5|$${\color{white}1x}$$|
|--conv --dir=FWD-D --attr-fpmath=bf16 mb50ic256ih14oc256oh14kh3ph1n"resnet-50:res4a-branch2b*6"|4.79|4.82|$${\color{white}0.994x}$$|
|--conv mb50ic256ih14oc256oh14kh3ph1n"resnet-50:res4a-branch2b*6"|11.4|11.5|$${\color{white}0.999x}$$|
|--conv --attr-fpmath=bf16 mb50ic256ih14oc256oh14kh3ph1n"resnet-50:res4a-branch2b*6"|4.78|4.82|$${\color{white}0.992x}$$|
|--conv --dir=FWD-D mb50ic256ih14oc1024oh14kh1ph0n"resnet-50:res4a-branch2c*6"|5.39|5.39|$${\color{white}0.999x}$$|
|--conv --dir=FWD-D --attr-fpmath=bf16 mb50ic256ih14oc1024oh14kh1ph0n"resnet-50:res4a-branch2c*6"|1.67|1.67|$${\color{white}1x}$$|
|--conv mb50ic256ih14oc1024oh14kh1ph0n"resnet-50:res4a-branch2c*6"|5.42|5.41|$${\color{white}1x}$$|
|--conv --attr-fpmath=bf16 mb50ic256ih14oc1024oh14kh1ph0n"resnet-50:res4a-branch2c*6"|1.67|1.68|$${\color{white}0.997x}$$|
|--conv --dir=FWD-D mb50ic1024ih14oc256oh14kh1ph0n"resnet-50:res4b-branch2a*5"|5.7|5.7|$${\color{white}1x}$$|
|--conv --dir=FWD-D --attr-fpmath=bf16 mb50ic1024ih14oc256oh14kh1ph0n"resnet-50:res4b-branch2a*5"|2.11|2.1|$${\color{white}1x}$$|
|--conv mb50ic1024ih14oc256oh14kh1ph0n"resnet-50:res4b-branch2a*5"|5.7|5.7|$${\color{white}1x}$$|
|--conv --attr-fpmath=bf16 mb50ic1024ih14oc256oh14kh1ph0n"resnet-50:res4b-branch2a*5"|2.11|2.09|$${\color{white}1.01x}$$|
|--conv --dir=FWD-D g1mb50ic1024ih14oc2048oh7kh1sh2ph0n"resnet-50:res5a-branch1"|11.7|11.8|$${\color{white}0.993x}$$|
|--conv --dir=FWD-D --attr-fpmath=bf16 g1mb50ic1024ih14oc2048oh7kh1sh2ph0n"resnet-50:res5a-branch1"|11.7|11.8|$${\color{white}0.994x}$$|
|--conv g1mb50ic1024ih14oc2048oh7kh1sh2ph0n"resnet-50:res5a-branch1"|11.8|11.8|$${\color{white}0.995x}$$|
|--conv --attr-fpmath=bf16 g1mb50ic1024ih14oc2048oh7kh1sh2ph0n"resnet-50:res5a-branch1"|11.8|11.8|$${\color{white}0.993x}$$|
|--conv --dir=FWD-D g1mb50ic1024ih14oc512oh7kh1sh2ph0n"resnet-50:res5a-branch2a"|2.93|2.95|$${\color{white}0.993x}$$|
|--conv --dir=FWD-D --attr-fpmath=bf16 g1mb50ic1024ih14oc512oh7kh1sh2ph0n"resnet-50:res5a-branch2a"|2.92|2.95|$${\color{white}0.992x}$$|
|--conv g1mb50ic1024ih14oc512oh7kh1sh2ph0n"resnet-50:res5a-branch2a"|2.94|2.95|$${\color{white}0.996x}$$|
|--conv --attr-fpmath=bf16 g1mb50ic1024ih14oc512oh7kh1sh2ph0n"resnet-50:res5a-branch2a"|2.94|2.95|$${\color{white}0.994x}$$|
|--conv --dir=FWD-D mb50ic512ih7oc512oh7kh3ph1n"resnet-50:res5a-branch2b*3"|10.6|10.7|$${\color{white}0.998x}$$|
|--conv --dir=FWD-D --attr-fpmath=bf16 mb50ic512ih7oc512oh7kh3ph1n"resnet-50:res5a-branch2b*3"|5.13|5.27|$${\color{white}0.974x}$$|
|--conv mb50ic512ih7oc512oh7kh3ph1n"resnet-50:res5a-branch2b*3"|10.7|10.7|$${\color{white}0.999x}$$|
|--conv --attr-fpmath=bf16 mb50ic512ih7oc512oh7kh3ph1n"resnet-50:res5a-branch2b*3"|5.21|5.27|$${\color{white}0.987x}$$|
|--conv --dir=FWD-D mb50ic512ih7oc2048oh7kh1ph0n"resnet-50:res5a-branch2c*3"|5.5|5.5|$${\color{white}1x}$$|
|--conv --dir=FWD-D --attr-fpmath=bf16 mb50ic512ih7oc2048oh7kh1ph0n"resnet-50:res5a-branch2c*3"|1.98|1.97|$${\color{white}1x}$$|
|--conv mb50ic512ih7oc2048oh7kh1ph0n"resnet-50:res5a-branch2c*3"|5.5|5.5|$${\color{white}1x}$$|
|--conv --attr-fpmath=bf16 mb50ic512ih7oc2048oh7kh1ph0n"resnet-50:res5a-branch2c*3"|1.98|1.98|$${\color{white}1x}$$|
|--conv --dir=FWD-D mb50ic2048ih7oc512oh7kh1ph0n"resnet-50:res5b-branch2a*2"|5.71|5.71|$${\color{white}1x}$$|
|--conv --dir=FWD-D --attr-fpmath=bf16 mb50ic2048ih7oc512oh7kh1ph0n"resnet-50:res5b-branch2a*2"|2.69|2.69|$${\color{white}1x}$$|
|--conv mb50ic2048ih7oc512oh7kh1ph0n"resnet-50:res5b-branch2a*2"|5.71|5.71|$${\color{white}1x}$$|
|--conv --attr-fpmath=bf16 mb50ic2048ih7oc512oh7kh1ph0n"resnet-50:res5b-branch2a*2"|2.69|2.7|$${\color{white}0.998x}$$|
|--eltwise --alg=gelu-erf --alpha=0 --beta=0 1536x384|0.0605|0.0605|$${\color{white}1x}$$|
|--eltwise --dt=bf16 --alg=gelu-erf --alpha=0 --beta=0 1536x384|0.0657|0.0657|$${\color{white}1x}$$|
|--eltwise --alg=exp --alpha=0 --beta=0 384x384|0.0103|0.0103|$${\color{white}1x}$$|
|--eltwise --alg=exp-dst --alpha=0 --beta=0 384x384|0.0103|0.0103|$${\color{white}1x}$$|
|--eltwise --alg=gelu-erf --alpha=0 --beta=0 384x384|0.0166|0.0166|$${\color{white}1x}$$|
|--eltwise --alg=gelu-tanh --alpha=0 --beta=0 384x384|0.0178|0.0181|$${\color{white}0.986x}$$|
|--eltwise --alg=relu-dst --alpha=0 --beta=0 384x384|0.00244|0.00244|$${\color{white}1x}$$|
|--eltwise --alg=tanh --alpha=0 --beta=0 384x384|0.0137|0.0137|$${\color{white}1x}$$|
|--eltwise --alg=tanh-dst --alpha=0 --beta=0 384x384|0.0137|0.0137|$${\color{white}1x}$$|
|--eltwise --tag=axb --alg=exp --alpha=0 --beta=0 384x384|0.0103|0.0103|$${\color{white}1x}$$|
|--eltwise --tag=axb --alg=exp-dst --alpha=0 --beta=0 384x384|0.0103|0.0103|$${\color{white}1x}$$|
|--eltwise --tag=axb --alg=gelu-erf --alpha=0 --beta=0 384x384|0.0166|0.0166|$${\color{white}1x}$$|
|--eltwise --tag=axb --alg=gelu-tanh --alpha=0 --beta=0 384x384|0.0178|0.0181|$${\color{white}0.986x}$$|
|--eltwise --tag=axb --alg=relu-dst --alpha=0 --beta=0 384x384|0.00244|0.00269|$${\color{white}0.909x}$$|
|--eltwise --tag=axb --alg=tanh --alpha=0 --beta=0 384x384|0.0137|0.0138|$${\color{white}0.991x}$$|
|--eltwise --tag=axb --alg=tanh-dst --alpha=0 --beta=0 384x384|0.0137|0.0137|$${\color{white}1x}$$|
|--eltwise --alg=elu --alpha=-2 --beta=0 384x384|0.0106|0.0107|$${\color{white}0.989x}$$|
|--eltwise --alg=relu --alpha=-2 --beta=0 384x384|0.00293|0.00317|$${\color{white}0.923x}$$|
|--eltwise --alg=swish --alpha=-2 --beta=0 384x384|0.0178|0.0178|$${\color{white}1x}$$|
|--eltwise --tag=axb --alg=elu --alpha=-2 --beta=0 384x384|0.0107|0.0107|$${\color{white}1x}$$|
|--eltwise --tag=axb --alg=relu --alpha=-2 --beta=0 384x384|0.00293|0.00305|$${\color{white}0.96x}$$|
|--eltwise --tag=axb --alg=swish --alpha=-2 --beta=0 384x384|0.0178|0.0179|$${\color{white}0.993x}$$|
|--eltwise --alg=linear --alpha=-2 --beta=3 384x384|0.00269|0.00269|$${\color{white}1x}$$|
|--eltwise --tag=axb --alg=linear --alpha=-2 --beta=3 384x384|0.00269|0.00281|$${\color{white}0.957x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=ba --dtag=Ab4a 384x384|0.00464|0.00464|$${\color{white}1x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=ba --dtag=Ab8a 384x384|0.00439|0.00439|$${\color{white}1x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=bf16 --stag=ba --dtag=BA8b4a 384x384|0.0083|0.00806|$${\color{white}1.03x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=bf16 --stag=ba --dtag=BA4b4a 384x384|0.0083|0.0083|$${\color{white}1x}$$|
|--reorder --allow-enum-tags-only=false --sdt=bf16 --ddt=f32 --stag=BA8b4a --dtag=abx 384x384|0.00781|0.00757|$${\color{white}1.03x}$$|
|--reorder --allow-enum-tags-only=false --sdt=bf16 --ddt=f32 --stag=BA4b4a --dtag=abx 384x384|0.0083|0.00806|$${\color{white}1.03x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=abx --dtag=abx 8x256x7x7|0.00391|0.00391|$${\color{white}1x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=abx --dtag=axb 8x256x7x7|0.00464|0.00439|$${\color{white}1.06x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=abx --dtag=aBx4b 8x256x7x7|0.00464|0.00439|$${\color{white}1.06x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=abx --dtag=aBx8b 8x256x7x7|0.00342|0.00342|$${\color{white}1x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=axb --dtag=abx 8x256x7x7|0.00537|0.00537|$${\color{white}1x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=axb --dtag=axb 8x256x7x7|0.00391|0.00391|$${\color{white}1x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=axb --dtag=aBx4b 8x256x7x7|0.00464|0.00439|$${\color{white}1.06x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=axb --dtag=aBx8b 8x256x7x7|0.00269|0.00269|$${\color{white}1x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx4b --dtag=abx 8x256x7x7|0.00464|0.00439|$${\color{white}1.06x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx4b --dtag=axb 8x256x7x7|0.00464|0.00439|$${\color{white}1.06x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx4b --dtag=aBx4b 8x256x7x7|0.00391|0.00391|$${\color{white}1x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx4b --dtag=aBx8b 8x256x7x7|0.00439|0.00439|$${\color{white}1x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx8b --dtag=abx 8x256x7x7|0.00342|0.00317|$${\color{white}1.08x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx8b --dtag=axb 8x256x7x7|0.00293|0.00269|$${\color{white}1.09x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx8b --dtag=aBx4b 8x256x7x7|0.00439|0.00415|$${\color{white}1.06x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=f32 --stag=aBx8b --dtag=aBx8b 8x256x7x7|0.00391|0.00366|$${\color{white}1.07x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=abx --dtag=abx 8x256x7x7|0.0452|0.0493|$${\color{white}0.916x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=abx --dtag=axb 8x256x7x7|0.011|0.011|$${\color{white}1x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=abx --dtag=aBx4b 8x256x7x7|0.011|0.011|$${\color{white}1x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=abx --dtag=aBx8b 8x256x7x7|0.011|0.0107|$${\color{white}1.02x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=axb --dtag=abx 8x256x7x7|0.00708|0.00708|$${\color{white}1x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=axb --dtag=axb 8x256x7x7|0.0061|0.0061|$${\color{white}1x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=axb --dtag=aBx4b 8x256x7x7|0.011|0.0107|$${\color{white}1.02x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=axb --dtag=aBx8b 8x256x7x7|0.00488|0.00488|$${\color{white}1x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx4b --dtag=abx 8x256x7x7|0.011|0.011|$${\color{white}1x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx4b --dtag=axb 8x256x7x7|0.011|0.011|$${\color{white}1x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx4b --dtag=aBx4b 8x256x7x7|0.0061|0.0061|$${\color{white}1x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx4b --dtag=aBx8b 8x256x7x7|0.011|0.0107|$${\color{white}1.02x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx8b --dtag=abx 8x256x7x7|0.011|0.011|$${\color{white}1x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx8b --dtag=axb 8x256x7x7|0.00488|0.00488|$${\color{white}1x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx8b --dtag=aBx4b 8x256x7x7|0.0107|0.0107|$${\color{white}1x}$$|
|--reorder --allow-enum-tags-only=false --sdt=f32 --ddt=s8 --stag=aBx8b --dtag=aBx8b 8x256x7x7|0.0061|0.0061|$${\color{white}1x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=abx --dtag=abx 8x256x7x7|0.00439|0.00415|$${\color{white}1.06x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=abx --dtag=axb 8x256x7x7|0.00708|0.00708|$${\color{white}1x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=abx --dtag=aBx4b 8x256x7x7|0.00732|0.00708|$${\color{white}1.03x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=abx --dtag=aBx8b 8x256x7x7|0.00732|0.00708|$${\color{white}1.03x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=axb --dtag=abx 8x256x7x7|0.00513|0.00488|$${\color{white}1.05x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=axb --dtag=axb 8x256x7x7|0.00439|0.00439|$${\color{white}1x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=axb --dtag=aBx4b 8x256x7x7|0.00708|0.00708|$${\color{white}1x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=axb --dtag=aBx8b 8x256x7x7|0.00342|0.00317|$${\color{white}1.08x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx4b --dtag=abx 8x256x7x7|0.00732|0.00708|$${\color{white}1.03x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx4b --dtag=axb 8x256x7x7|0.00708|0.00708|$${\color{white}1x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx4b --dtag=aBx4b 8x256x7x7|0.00439|0.00439|$${\color{white}1x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx4b --dtag=aBx8b 8x256x7x7|0.00732|0.00708|$${\color{white}1.03x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx8b --dtag=abx 8x256x7x7|0.00732|0.00708|$${\color{white}1.03x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx8b --dtag=axb 8x256x7x7|0.00342|0.00342|$${\color{white}1x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx8b --dtag=aBx4b 8x256x7x7|0.00708|0.00708|$${\color{white}1x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=f32 --stag=aBx8b --dtag=aBx8b 8x256x7x7|0.00439|0.00415|$${\color{white}1.06x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=abx --dtag=abx 8x256x7x7|0.00391|0.00366|$${\color{white}1.07x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=abx --dtag=axb 8x256x7x7|0.00439|0.00439|$${\color{white}1x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=abx --dtag=aBx4b 8x256x7x7|0.00464|0.00439|$${\color{white}1.06x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=abx --dtag=aBx8b 8x256x7x7|0.00439|0.00439|$${\color{white}1x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=axb --dtag=abx 8x256x7x7|0.00635|0.00635|$${\color{white}1x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=axb --dtag=axb 8x256x7x7|0.00391|0.00366|$${\color{white}1.07x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=axb --dtag=aBx4b 8x256x7x7|0.00464|0.00439|$${\color{white}1.06x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=axb --dtag=aBx8b 8x256x7x7|0.00269|0.00244|$${\color{white}1.1x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx4b --dtag=abx 8x256x7x7|0.00464|0.00439|$${\color{white}1.06x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx4b --dtag=axb 8x256x7x7|0.00439|0.00439|$${\color{white}1x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx4b --dtag=aBx4b 8x256x7x7|0.00391|0.00366|$${\color{white}1.07x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx4b --dtag=aBx8b 8x256x7x7|0.00439|0.00439|$${\color{white}1x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx8b --dtag=abx 8x256x7x7|0.00439|0.00439|$${\color{white}1x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx8b --dtag=axb 8x256x7x7|0.00293|0.00269|$${\color{white}1.09x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx8b --dtag=aBx4b 8x256x7x7|0.00439|0.00415|$${\color{white}1.06x}$$|
|--reorder --allow-enum-tags-only=false --sdt=s8 --ddt=s8 --stag=aBx8b --dtag=aBx8b 8x256x7x7|0.00391|0.00366|$${\color{white}1.07x}$$|

