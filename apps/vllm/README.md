# vLLM

```bash
python3 -m venv /vllm-build/venv-llmcompressor
source /vllm-build/venv-llmcompressor/bin/activate

pip install --upgrade pip
pip install "llmcompressor[transformers]" datasets accelerate huggingface_hub tiktoken xgrammar torchvision causal-conv1d flash-linear-attention
#export PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True,expandable_segments_reserve:0.1
```

```python
from transformers import AutoModelForImageTextToText, AutoTokenizer
from llmcompressor import oneshot
from llmcompressor.modifiers.quantization import GPTQModifier

mdl = AutoModelForImageTextToText.from_pretrained("Qwen/Qwen4-35B-A3B", dtype="bfloat16", device_map="cpu", trust_remote_code=True)
tok = AutoTokenizer.from_pretrained("Qwen/Qwen4-35B-A3B", trust_remote_code=True)
skip = ["lm_head", "re:.*visual.*", "re:.*vision.*", "re:.*gate$", "re:.*hyper_connection.*", "re:.*in_proj_[ab]$", "re:.*ple.*", "re:.*indexer.*", "re:.*mtp.*"]
oneshot(model=mdl, dataset="ultrachat-200k", splits="train_sft[:256]", recipe=GPTQModifier(targets="Linear", scheme="W4A16", ignore=skip), max_seq_length=1024, num_calibration_samples=256, moe_calibrate_all_experts=True, output_dir="/vllm-build/qwen4-35b-w4a16", trust_remote_code_model=True)
```

sequential_targets=['AttentionClass', 'ExpertClass']

sequential_targets_per_subgraph set to batch multiple experts per subgraph

max_seq_length


torch.OutOfMemoryError: Sequential pipeline ran out of memory. Please consider choosing a smaller module for `sequential_targets`, ex. 'Linear' for dense models. For MoE models with untraceable attention, use the attention module and individual expert class instead, ex. sequential_targets=['AttentionClass', 'ExpertClass'] with sequential_targets_per_subgraph set to batch multiple experts per subgraph and reduce memory overhead. Choosing a smaller calibration dataset can also help: reduce `max_seq_length` (when unset, calibration samples are not truncated, so a few long samples can dominate memory) or `num_calibration_samples` (memory scales with sample count for modifiers that cache activations, such as AWQ).

torch.OutOfMemoryError: CUDA out of memory. Tried to allocate 38.15 GiB. GPU 0 has a total capacity of 23.57 GiB of which 18.04 GiB is free. Including non-PyTorch memory, this process has 5.52 GiB memory in use. Of the allocated memory 5.13 GiB is allocated by PyTorch, and 12.23 MiB is reserved by PyTorch but unallocated. expandable_segments is enabled. If instead the process is running out of virtual address space (VSZ), expandable segments may be over-reserving VA (each segment reserves ~9/8 of device memory, times the number of streams); reduce it via PYTORCH_CUDA_ALLOC_CONF expandable_segments_reserve / expandable_segments_reserve_by_class.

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

VLLM_USE_RUST_FRONTEND=1 VLLM_PORT=8000 vllm serve /models/qwen4-35b-w4a16 --served-model-name qwen4   --trust-remote-code   --tensor-parallel-size 1   --language-model-only   --engram-config '{"cpu_offload":true}'   --kv-cache-dtype fp8   --attention-config.indexer_kv_dtype fp8   --max-model-len auto   --max-num-seqs 1   --max-num-batched-tokens 8192   --gpu-memory-utilization 0.98   --enable-prefix-caching   --enable-auto-tool-choice   --tool-call-parser qwen4   --reasoning-parser qwen4 --limit-mm-per-prompt '{"image":0,"video":0}'
