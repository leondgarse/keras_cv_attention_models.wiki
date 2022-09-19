I would like to talk little about the package history here. Though a large bunch of components are ported from `timm` now, this repo is not created as a Keras version of `timm` in the first place. It's actually created even before I know `timm` package, by merging my previous `Keras_volo` / `Keras_botnet` repo, also Keras `halonet` / `cotnet` implementation, thus got the word `attention` in the package name. Though many models in this repo are not related with `attention` now, this name is remained.

## Currently under working (Just run out of spare time...)
- [ ] COCO training.
- [ ] Distillation training.
- [ ] [Meta Knowledge Distillation](https://arxiv.org/abs/2202.07940) and [CONTRASTIVE REPRESENTATION DISTILLATION].(https://arxiv.org/pdf/1910.10699.pdf).
- [ ] Port `MaxVit` / `CoatNet` / `BEITV2` from [timm](https://github.com/rwightman/pytorch-image-models).
- [ ] [Other PyTorch Models](https://github.com/leondgarse/keras_cv_attention_models/wiki/Roadmap#other-pytorch-models).
## 2022.09.12 under working
- [x] Token label basic training test. Including related `random_flip_left_right` / `cutmix` / `mixup` / `random_crop_and_resize` for `token_label` data. **This is a large change in `data.py`**. - `2022.04.30`
- [ ] ~Token label further improvement~.
- [x] Distillation basic implementation. - `2022.05.05`
- [x] `CMTTiny` fine-tune 224. - `2022.05.07`
- [x] `SwinTransformerV2Tiny_ns` training 160 -> 224. - `2022.05.18`
- [x] Retrain `CoAtNet0` using `vv_dim = key_dim`. `160` accuracy `80.50 -> 80.48`, `224` accuracy `82.23 -> 82.21`, just acceptable. - `2022.04.24`
- [x] Port `ConvNeXtTiny` / `ConvNeXtSmall` + `224` / `384` + `imagenet21k` weights from [Github facebookresearch/ConvNeXt](https://github.com/facebookresearch/ConvNeXt). - `2022.04.22`
- [x] Port [Keras DaViT](https://github.com/leondgarse/keras_cv_attention_models/tree/main/keras_cv_attention_models/davit) from [Github dingmyu/davit](https://github.com/dingmyu/davit). - `2022.04.26`
- [x] Port [Keras NAT](https://github.com/leondgarse/keras_cv_attention_models/tree/main/keras_cv_attention_models/nat) from [Github SHI-Labs/Neighborhood-Attention-Transformer](https://github.com/SHI-Labs/Neighborhood-Attention-Transformer). - `2022.05.11`
- [x] Port [Keras SwinTransformerV2](https://github.com/leondgarse/keras_cv_attention_models/tree/main/keras_cv_attention_models/swin_transformer_v2) new weights from [Github microsoft/Swin-Transformer](https://github.com/microsoft/Swin-Transformer). - `2022.05.16`
- [x] Port `CMTTiny_torch` / `CMTSmall_torch` / `CMTBig_torch` from [Github ggjy/CMT.pytorch](https://github.com/ggjy/CMT.pytorch). - `2022.06.30`
- [x] Port [Keras EdgeNeXt](https://github.com/leondgarse/keras_cv_attention_models/tree/main/keras_cv_attention_models/edgenext) from [Github mmaaz60/EdgeNeXt](https://github.com/mmaaz60/EdgeNeXt). - `2022.07.15`
- [x] Port [Keras GCVit](https://github.com/leondgarse/keras_cv_attention_models/tree/main/keras_cv_attention_models/gcvit) from [Github NVlabs/GCVit](https://github.com/NVlabs/GCVit). - `2022.07.19`
- [x] Port [Keras EfficientFormer](https://github.com/leondgarse/keras_cv_attention_models/tree/main/keras_cv_attention_models/efficientformer) from [Github snap-research/efficientformer](https://github.com/snap-research/efficientformer). - `2022.07.23`
- [x] Port [Keras MobileViT_V2](https://github.com/leondgarse/keras_cv_attention_models/tree/main/keras_cv_attention_models/mobilevit) from [Github apple/ml-cvnets](https://github.com/apple/ml-cvnets). - `2022.07.25`
- [x] Port [Keras HorNet](https://github.com/leondgarse/keras_cv_attention_models/tree/main/keras_cv_attention_models/hornet) from [Github raoyongming/hornet](https://github.com/raoyongming/hornet). - `2022.09.12`
## 2022.04.20 under working
- [x] **Modified using `anchors_mode` in `[anchor_free, yolor, efficientdet]` instead of all previous `use_anchor_free_mode` and `use_yolor_anchors_mode` in `training` / `evaluating` / `model structure`**. - `2022.04.15`
- [x] YOLOR training strategy.
  - [x] Perspective and scale [random_perspective](https://github.com/WongKinYiu/yolor/blob/main/utils/datasets.py#L1142). - `2022.03.25`
  - [x] Anchor assign [build_targets](https://github.com/WongKinYiu/yolor/blob/main/utils/loss.py#L127). - `2022.03.25`
  - [x] BCE + Focal loss [compute_loss](https://github.com/WongKinYiu/yolor/blob/main/utils/loss.py#L62). - `2022.03.25`
  - [x] Basic train test. - `2022.04.19`
- [x] Training custom dataset. - `2022.03.29`
- [x] Port [Keras WaveMLP](https://github.com/leondgarse/keras_cv_attention_models/tree/main/keras_cv_attention_models/mlp_family#wavemlp) from [Github huawei-noah/wavemlp_pytorch](https://github.com/huawei-noah/CV-Backbones/tree/master/wavemlp_pytorch). - `2022.03.30`
- [x] Port [Keras MobileViT](https://github.com/leondgarse/keras_cv_attention_models/tree/main/keras_cv_attention_models/mobilevit) from [Github apple/ml-cvnets/mobilevit](https://github.com/apple/ml-cvnets/blob/main/cvnets/models/classification/mobilevit.py). - `2022.04.02`
- [x] Port from `timm`: `regnety_040` / `regnety_064` / `regnety_080` / `regnetz_c16_evos` / `regnetz_d8_evos`. - `2022.04.05`
- [x] Port [Keras SwinTransformerV2](https://github.com/leondgarse/keras_cv_attention_models/tree/main/keras_cv_attention_models/swin_transformer_v2) from [timm swin_transformer_v2_cr](https://github.com/rwightman/pytorch-image-models/blob/master/timm/models/swin_transformer_v2_cr.py). - `2022.04.06`
- [x] Fix YOLOX COCO evaluation. - `2022.03.28`
- [x] Fix YOLOR COCO evaluation. - `2022.04.11`
- [x] Port from timm: [mobilenetv3 / fbnetv3 / lcnet / tinynet](https://github.com/rwightman/pytorch-image-models/blob/master/timm/models/mobilenetv3.py). `LCNet150 / LCNet200 / LCNet250` from [Github PaddlePaddle/PaddleClas](https://github.com/PaddlePaddle/PaddleClas) - `2022.04.13`
- [x] Port from `timm`: `ResNeXt101W_64` / `EfficientNetV2T_GC`. - `2022.04.20`
- [x] `aotnet50 + evonorm + A3` training test. Accuracy improved from basic `78.47` -> `78.66` on `224`. - `2022.04.18`
## 2022.03.21 under working
- [x] YOLOX training strategy.
  - [x] Share / rotate / translate bboxes. - `2022.02.23`
  - [x] Mosaic augment. - `2022.02.24`
  - [x] Anchor free mode, dynamically assign foreground / background. - `2022.03.02`
  - [x] l1_target_loss / loss_iou / loss_obj / loss_cls. - `2022.03.07`
  - [x] Basic train test. - `2022.03.13`
- [x] Fine-tune `CoAtNet A3 160` to 224 using magnitude 15. Accuracy improved from `82.06` -> `82.23`. - `2022.03.08`
- [x] Port [Keras UniFormer](https://github.com/leondgarse/keras_cv_attention_models/tree/main/keras_cv_attention_models/uniformer) from [Github Sense-X/UniFormer](https://github.com/Sense-X/UniFormer/tree/main/image_classification). - `2022.03.11`
- [x] [Keras CMT](https://github.com/leondgarse/keras_cv_attention_models/tree/main/keras_cv_attention_models/cmt) training, 305 epochs. - `2022.03.21`
- [x] YOLOR model architecture and converted weights, `CSP` / `CSPX`. - `2022.03.16`
- [x] YOLOR anchors and prediction. - `2022.03.18`
- [x] Port YOLOR weights `P6` / `W6` / `E6` / `D6`. - `2022.03.19`
- [ ] ~Port `efficientdet` weights from [automl efficientdet/Det-AdvProp](https://github.com/google/automl/blob/master/efficientdet/Det-AdvProp.md)~.
- [ ] ~Port `efficientnetv2_ds` weights from [rwightman/efficientdet-pytorch](https://github.com/rwightman/efficientdet-pytorch)~.
## 2022.02.20 under working.
- [x] Update BEIT `MultiHeadRelativePositionalEmbedding` w/o transpose. **Be caution of this update if wanna reload earlier own pre-trained `BEIT` / `CoAtNet` models**.
- [x] Re-format model weights names with multiple input resolutions.
- [x] COCO AP / AR evaluation.
- [x] Upload EfficientDetLite models.
- [x] CoAtNet A3 160 + weight_decay excluding positional_embedding. Accuracy improved from `80.19` -> `80.50`.
- [x] Fine-tune `CoAtNet A3 160` to 224 using magnitude 10 + weight_decay excluding positional_embedding. Accuracy improved from `81.99` -> `82.06`.
- [x] Upload YOLOX model architecture and converted weights.
- [x] YOLOX prediction.
## 2022.01.20 under working
- [x] Upload `EfficientDet`.
- [x] COCO dataset load and `FocalLossWithBbox`.
- [x] set `anti_alias` as default `True` for train and test. [imagenet#comparing-resize-methods-bicubic-or-bilinear](https://github.com/leondgarse/keras_cv_attention_models/tree/main/keras_cv_attention_models/imagenet#comparing-resize-methods-bicubic-or-bilinear).
- [x] [Keras CoAtNet](https://github.com/leondgarse/keras_cv_attention_models/tree/main/keras_cv_attention_models/coatnet) training, CoAtNet0 224.
- [x] Imagenet training readme document.
- [x] Trying COCO training...
## 2021.12.28 under working
- [x] Some compare on [Keras CoAtNet](https://github.com/leondgarse/keras_cv_attention_models/tree/main/keras_cv_attention_models/coatnet) architecture.
- [x] CoATNet0 A3 with `drop_connect_rate=0.2` and `0.05`.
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
- [ ] [Github LeapLabTHU/DAT](https://github.com/LeapLabTHU/DAT).
- [ ] [Github facebookresearch/cait_models](https://github.com/facebookresearch/deit/blob/main/cait_models.py).
- [ ] [Github UKPLab/sentence-transformers](https://github.com/UKPLab/sentence-transformers).
- [ ] [Github Annbless/ViTAE](https://github.com/Annbless/ViTAE).
- [ ] [Github ylingfeng/DynamicMLP](https://github.com/ylingfeng/DynamicMLP).
- [ ] [Github microsoft/DynamicHead](https://github.com/microsoft/DynamicHead).
- [ ] [Github IDEACVR/DINO](https://github.com/IDEACVR/DINO).
- [ ] [Github hustvl/TopFormer](https://github.com/hustvl/TopFormer).
- [ ] [Github dqshuai/metaformer](https://github.com/dqshuai/metaformer).
- [ ] [Github PaddleClas/mixformer](https://github.com/chensnathan/PaddleClas/blob/mixformer_develop/ppcls/arch/backbone/model_zoo/mixformer.py).
- [ ] [Github idstcv/ZenNAS](https://github.com/idstcv/ZenNAS).
- [ ] [Github PaddlePaddle/pp_hgnet](https://github.com/PaddlePaddle/PaddleClas/blob/release/2.4/ppcls/arch/backbone/legendary_models/pp_hgnet.py).
- [ ] [Github sail-sg/iFormer](https://github.com/sail-sg/iFormer).
- [ ] [Github huawei-noah/Efficient-AI-Backbones/vig_pytorch](https://github.com/huawei-noah/Efficient-AI-Backbones/tree/master/vig_pytorch).
- [ ] [Github yolov6/models](https://github.com/meituan/YOLOv6/tree/main/yolov6/models).
- [ ] [Github WongKinYiu/yolov7](https://github.com/WongKinYiu/yolov7).
- [ ] [Github google-research/maxvit](https://github.com/google-research/maxvit).
- [ ] [Github bytedance/next-vit](https://github.com/bytedance/next-vit).