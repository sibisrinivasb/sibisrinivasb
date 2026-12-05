# B. Sibisrinivas

Independent researcher working on document AI at [Torvex Labs](https://github.com/torvexlabs).

I work on reading tables in documents: recovering their structure, reading their text, and scoring the result.

**Current work**

- [LynxTEDS](https://github.com/torvexlabs/lynxteds): TEDS and TEDS-S for table recognition, with the same scores as the official code, 78 to 724 times faster. `pip install lynxteds`
- LynxTSR and LynxOCR: a table structure recogniser and an OCR model for tables. To be released in December 2026.

**Merged contributions to other projects**

- huggingface/transformers: loading DETR-family configs that store `backbone_kwargs=None` ([#51027](https://github.com/huggingface/transformers/pull/51027)) or `dilation=None` ([#50934](https://github.com/huggingface/transformers/pull/50934)).
- huggingface/pytorch-image-models: the padding of the HGNetV2 stem max pool for B0 to B3 ([#2904](https://github.com/huggingface/pytorch-image-models/pull/2904)).
- mindee/doctr: rowspan and colspan for merged table cells in the HTML export ([#2226](https://github.com/mindee/doctr/pull/2226)), and the early stop of MASTER decoding kept out of the ONNX export ([#2225](https://github.com/mindee/doctr/pull/2225)).

**Earlier tools**

- [UniMERNet ONNX](https://github.com/torvexlabs/unimernet-onnx): ONNX Runtime inference for UniMERNet formula recognition.
- [Torvex Extract](https://github.com/torvexlabs/torvex-extract) and [Torvex Bench](https://github.com/torvexlabs/torvex-bench): a PDF extraction engine and its benchmark harness.
- [ClearVault](https://github.com/sibisrinivasb/clearvault): evidence retrieval for financial and compliance documents.
