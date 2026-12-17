# Qwen4-35B-A3B-Cyber

Local desktop runtime and **Rust** quantization planner for **Qwen4-35B-A3B-Cyber**—security-tuned **Qwen4-35B-A3B** sparse Mixture-of-Experts weights (`35B` total MoE + `20B` engram/n-gram lookup tables, `~3B` active parameters per token, `1M` Gated DeltaNet context) built for offline AppSec code review and SecOps triage.

<p align="center">
<img width="238" height="233" alt="images1" src="https://github.com/user-attachments/assets/6c1bbabc-23b5-41a2-9a72-c3759ec76a83" /><img width="601" height="552" alt="images2" src="https://github.com/user-attachments/assets/60485f47-8b4e-4056-9705-75845835846a" />

<img width="1428" height="796" alt="images3" src="https://github.com/user-attachments/assets/f860ce06-a4aa-4685-b7db-bc4e8e7e3578" />
<img width="437" height="296" alt="images4" src="https://github.com/user-attachments/assets/2cdbca7d-5181-41e4-ba60-eddcfbda81c4" />


## Security MoE Quantization and Engram Tables
- **Memory & VRAM sizing**: calculates exact GGUF expert block placement across system RAM and GPU VRAM using [`cyber_quant.rs`](files/src/cyber_quant.rs).
- **1M DeltaNet audit windows**: budgets repository-wide security scans and log triage slices inside [`deltanet_budget.rs`](files/src/deltanet_budget.rs).

<p align="center">
<img width="804" height="577" alt="images5" src="https://github.com/user-attachments/assets/aa044cec-aeab-4e87-8f62-5b15938c2c54" />
<img width="792" height="555" alt="images6" src="https://github.com/user-attachments/assets/b0fb943a-d7c4-4a51-a30f-a3d9048be610" />


## Offline AppSec Inference Endpoint
1. Dispatches local security audit completions against `127.0.0.1:11434` via [`ollama_bridge.rs`](files/src/ollama_bridge.rs).
2. Inspect Rust workspace configuration in [`files/Cargo.toml`](files/Cargo.toml).

<img width="1852" height="867" alt="images7" src="https://github.com/user-attachments/assets/4824794d-22ce-437f-910e-e4d27bbc8d10" />
