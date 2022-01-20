Welcome to the keras_cv_attention_models wiki!
## 2022.01.20 under working
- [ ] [Keras CoAtNet](https://github.com/leondgarse/keras_cv_attention_models/tree/main/keras_cv_attention_models/coatnet) training.
- [ ] Imagenet training readme document.
- [ ] Trying COCO training...
## 2021.12.28 under working
- [x] Some compare on [Keras CoAtNet](https://github.com/leondgarse/keras_cv_attention_models/tree/main/keras_cv_attention_models/coatnet) architecture.
    | Model       | stem                      | res_MBConv block      | res_mhsa block        | res_ffn block                 |
    | ----------- | ------------------------- | --------------------- | --------------------- | ----------------------------- |
    | CoAtNet0_1  | conv,bn,gelu,conv         | prenorm bn + gelu, V2 | prenorm bn + gelu, V2 | bn,conv,gelu,conv             |
    | CoAtNet0_2  | conv,bn,gelu,conv         | prenorm bn, V2        | prenorm bn, V2        | bn,conv,gelu,conv             |
    | CoAtNet0_3  | conv,bn,gelu,conv         | prenorm bn, V1        | prenorm bn, V1        | bn,conv,gelu,conv             |
    | CoAtNet0_4  | conv,bn,gelu,conv         | prenorm bn, V1        | prenorm ln, V1        | ln,conv,gelu,conv             |
- [x] CoATNet0 A3 with `drop_connect_rate=0.2`.
- [x] `reload_model_weights_with_mismatch` for `HaloNet`.
- [x] Progressive training test on cifar10.
- [x] Progressive training test on imagenet, input `[96, 128, 160]`, A3.
- [x] Learning rate cosine decay with restart training test on imagenet, `--lr_decay_steps 33`.
## 2021.12.06 under working
- [x] Port recent [timm](https://github.com/rwightman/pytorch-image-models) halonets and botnets.
  - [x] eca_halonext26ts
  - [x] sebotnet33ts_256
  - [x] halonet50ts
  - [x] halo2botnet50ts_256
  - [x] regnetz_d8
  - [x] regnetz_e8
  - [ ] ~vit_base_patch8_224~
- [x] Clean code for imagenet training.
- [x] Merge [Github leondgarse/keras_efficientnet_v2](https://github.com/leondgarse/keras_efficientnet_v2).
- [x] Reproduce [ResNet Strikes Back](https://arxiv.org/abs/2110.00476) `A2` result.
- [x] Upload [Keras CoAtNet0](https://github.com/leondgarse/keras_cv_attention_models/tree/main/keras_cv_attention_models/coatnet) `160` `A3` result.
- [x] Better support for `TFLite`. Add `model_surgery` functions for `TFLite` conversion, including `gelu` / `extract_pathes` / `group Conv2D`.
- [ ] ~[Keras CMT](https://github.com/leondgarse/keras_cv_attention_models/tree/main/keras_cv_attention_models/cmt) training~.
## 2021.10.25 under working
- [x] Port [beit](https://github.com/leondgarse/keras_cv_attention_models/tree/main/keras_cv_attention_models/beit) from [microsoft/beit](https://github.com/microsoft/unilm/tree/master/beit).
- [x] Port [RegNetZ](https://github.com/leondgarse/keras_cv_attention_models/tree/main/keras_cv_attention_models/resnet_family#regnetz) from [timm](https://github.com/rwightman/pytorch-image-models).
## 2021.10.14 under working
- [x] Update `HaloNet` / `BotNet` / `CotNet` / `ResNest` using `AotNet`, like `timm` using `byobnet` / `byoanet`.
- [x] Port `BotNextECA26T` / `HaloNextECA26T` / `RegNetZ` / `HaloRegNetZB` from [timm](https://github.com/rwightman/pytorch-image-models).
- [x] Update imagenet training data augment `Randaug` / `RRC` / `cutmix` / `RandomErasing` and others according to [timm](https://github.com/rwightman/pytorch-image-models).
- [x] Reproduce [ResNet Strikes Back](https://arxiv.org/abs/2110.00476) `A3` result.
- [ ] ~Port model from [ResNet Strikes Back](https://arxiv.org/abs/2110.00476) released in [timm releases/tag/v0.1-rsb-weights](https://github.com/rwightman/pytorch-image-models/releases/tag/v0.1-rsb-weights) and others~.
- [x] Port `RegNet` from [timm/models/regnet.py](https://github.com/rwightman/pytorch-image-models/blob/master/timm/models/regnet.py).
## 2021.10.09 under working
- [x] [Keras HaloNet](https://github.com/leondgarse/keras_cv_attention_models/tree/main/keras_cv_attention_models/halonet) `HaloNet50` weights reload from [timm releases/tag/v0.1-attn-weights](https://github.com/rwightman/pytorch-image-models/releases/tag/v0.1-attn-weights).
## Other PyTorch models
- [ ] [Github microsoft/CvT](https://github.com/microsoft/CvT).
- [ ] [Github microsoft/CSWin-Transformer](https://github.com/microsoft/CSWin-Transformer).
- [ ] [Github ShoufaChen/CycleMLP](https://github.com/ShoufaChen/CycleMLP).
- [ ] [Github pengzhiliang/Conformer](https://github.com/pengzhiliang/Conformer).
- [ ] [Github LeapLabTHU/DAT](https://github.com/LeapLabTHU/DAT)
- [ ] [Github facebookresearch/cait_models](https://github.com/facebookresearch/deit/blob/main/cait_models.py)
## Other interesting papers without official open source code
- [ ] [PDF 2110.02178 MOBILEVIT: LIGHT-WEIGHT, GENERAL-PURPOSE, AND MOBILE-FRIENDLY VISION TRANSFORMER](https://arxiv.org/pdf/2110.02178.pdf).
- [ ] [PDF 2109.15099 PP_LCNET: A Lightweight CPU Convolutional Neutral Network](https://arxiv.org/pdf/2109.15099.pdf).