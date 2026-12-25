# vLLM

```bash
python3 -m venv /vllm-build/venv-llmcompressor
source /vllm-build/venv-llmcompressor/bin/activate

pip install --upgrade pip
pip install "llmcompressor[transformers]" datasets accelerate huggingface_hub tiktoken xgrammar torchvision causal-conv1d flash-linear-attention
```

```python
from transformers import AutoModelForImageTextToText, AutoTokenizer
from llmcompressor import oneshot
from llmcompressor.modifiers.quantization import GPTQModifier
from llmcompressor.utils import load_context

model_id = "Qwen/Qwen4-35B-A3B"

mdl = AutoModelForImageTextToText.from_pretrained(
    model_id,
    dtype="bfloat16",
    # device_map="cpu",
    trust_remote_code=True,
)

tok = AutoTokenizer.from_pretrained(model_id, trust_remote_code=True)

skip = [
    "lm_head",
    "re:.*visual.*",
    "re:.*vision.*",
    "re:.*gate$",
    "re:.*hyper_connection.*",
    "re:.*in_proj_[ab]$",
    "re:.*ple.*",
    "re:.*indexer.*",
    "re:.*mtp.*",
]

recipe = GPTQModifier(
    targets="Linear",
    scheme="W3A16",
    ignore=skip,
#    batched_quantization=1,
)

oneshot(
    model=mdl,
    tokenizer=tok,
    dataset="ultrachat-200k",
    splits="train_sft[:128]",
    recipe=recipe,
#    pipeline="datafree",
#    max_seq_length=512,
#    num_calibration_samples=128,
#    sequential_targets=["Linear"],
#    offload_device="cpu",
#    moe_calibrate_all_experts=True,
    output_dir="/vllm-build/qwen4-35b-w3a16",
    trust_remote_code_model=True,
)
```
