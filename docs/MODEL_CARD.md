---
license: apache-2.0
library_name: onnx
pipeline_tag: image-classification
tags:
  - onnxruntime
  - experimental
---
# Document Orientation

Grayscale CNN for document rotation in counterclockwise degrees.

## Model details

- **Status** Experimental candidate for offline evaluation.
- **Runtime** ONNX Runtime CPU with one intra-op and one inter-op thread.
- **Input** Float32 NCHW, ['dynamic', 1, 96, 96]. Supply upright pixels. EXIF rotation is left to the caller.
- **Default export** `fp32`. Use `--variant` to select an export.
- **Scope** Independent production accuracy and end-to-end latency remain unverified.

| Variant | Artifact | Bytes |
| --- | --- | ---: |
| fp32 | models/document-orientation-fp32.onnx | 188,079 |

## Inference

Run from a complete repository checkout with Python 3.12.

```sh
python -m pip install -r requirements.txt
shasum -a 256 -c SHA256SUMS
python infer.py input.jpg
```

## Training and evaluation

Training used 1,716 quarter turns of teacher-approved documents.

368/380 on the internal holdout. The prediction describes observed rotation.

The repository contains a training summary and inference artifacts. Training data and optimizer state remain outside the repository. Use independent labels before making automated decisions.

## Provenance

Training used internally prepared examples. The exported classifier operates on the preprocessed input described above.

[GitHub project](https://github.com/imsobluu/document-orientation)

## License

The code and model weights are licensed under the [Apache License 2.0](https://huggingface.co/imsobluu/document-orientation/blob/main/LICENSE). Third-party materials retain their respective licenses.
