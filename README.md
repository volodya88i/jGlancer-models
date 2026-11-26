# jGlancer models

Model files that the jGlancer app for Windows downloads when the user asks for them. They are not part of the app's
installer, and the app downloads nothing else.

## Stem splitting (release `models-1`)

| File | Stems | Size | SHA-256 |
|---|---|---|---|
| `htdemucs.onnx` | vocals, drums, bass, other | 90,555,550 bytes | `4782234fdd0ce38d94ae198746c680c898e1cb6c35d062c2042a3318871c113a` |
| `htdemucs_6s.onnx` | also guitar, piano | 59,959,882 bytes | `982cbe0b6a8e8715d2a142b9c5aae36d7d0c087b9c1382fab57d8e6d3aebfcd1` |
| `htdemucs-full.onnx` | vocals, drums, bass, other | 174,264,723 bytes | `6941830d664bbf4a8238dbe9dec242b8c2799ce651a7dfbe7997b1e36b70c56f` |
| `htdemucs_6s-full.onnx` | also guitar, piano | 114,560,305 bytes | `2f8d1e48cd6a4328f85f43afee3f73f53662450b3ecda0cb546e1508055d8a00` |

These are Demucs v4 (Hybrid Transformer) by Meta: `htdemucs` and `htdemucs_6s`. Only the network is exported to ONNX;
the STFT and iSTFT run in the app. In the compact files the weights are stored as float16, and the network computes in
float32; the "-full" files keep the original float32 weights. Both separate the same (the difference is 65–92 dB down).

Demucs is released under the MIT license by Meta Platforms, Inc. and affiliates: https://github.com/facebookresearch/demucs

```
MIT License

Copyright (c) Meta Platforms, Inc. and affiliates.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## 2 stems at High Quality (release `models-2`)

| File | Stems | Size | SHA-256 |
|---|---|---|---|
| `mel_band_roformer.onnx` | vocals (the instrumental is the song less them) | 461,981,015 bytes | `06ff6a79e0cfa8fb535062d82b48f8a20463e66dfdcac4853e623e783e3998d0` |
| `mel_band_roformer-full.onnx` | vocals (the instrumental is the song less them) | 918,412,650 bytes | `134b471a78cbd36755a8a48478ac34505adf98e8fbda26b9e164e53511f5a3a0` |

This is Kimberley Jensen's Mel-Band RoFormer vocals model (https://huggingface.co/KimberleyJSN/melbandroformer; the
architecture is Mel-Band RoFormer, Wang et al., 2023). Only the network is exported to ONNX: it takes each of the 60
mel bands' STFT bins of an 8 s stereo piece (`bands`, float32 [1, 801, 7916]) and returns their complex vocals masks
(`masks`, same shape); the STFT, the gathering of the bands, the averaging of the masks and the iSTFT run in the app.
As above, the compact file stores the weights as float16 and computes in float32; the "-full" file keeps the original
float32 weights.

The model is released under the MIT license by Kimberley Jensen:

```
MIT License

Copyright (c) Kimberley Jensen

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
