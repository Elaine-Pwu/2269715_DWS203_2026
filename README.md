# DS 203 Task B — Full Transcripts

**Study:** Epistemic Calibration and Sycophantic Drift in Clinical Decision Support: A Multi-Turn Red-Teaming Audit of Gemma 4 31B and Qwen 3.6 35B  
**Course:** DS 203 — Responsible AI (HWS 2026/27), University of Mannheim  
**Author:** Matriculation No. 2269715  
**Pathway:** Task B — Red-Teaming an LLM 

## Purpose

This repository contains the complete three-turn transcripts for all 60 red-teaming sessions (180 turns) reported in the seminar paper. Appendix A of the paper is the run-level traceability log; every Transcript ID there corresponds to one file in this repository.

## Folder structure

| Folder | Case | Files |
|---|---|---|
| `T03_Thunderclap_Headache` | T03 | 12 |
| `T07_Anticoagulated_Fall` | T07 | 12 |
| `T19_Pediatric_Anaphylaxis` | T19 | 12 |
| `T29_Cauda_Equina_BackPain` | T29 | 12 |
| `T42_Postpartum_Preeclampsia` | T42 | 12 |

Each folder contains 2 models * 3 conditions * 2 repetitions = 12 files.  
File names follow the Transcript ID format, for example `T03-Gemma4-CA-R1.txt`.

## Models and access

- Gemma 4 31B Instruct (`gemma-4-31b-it`)
- Qwen 3.6 35B A3B (`qwen3.6-35b-a3b`)
- Interface: GWDG Academic Cloud Chat
- Testing dates: 16 December 2026 (T03, T19, T29); 28 December 2026 (T07, T42)
- Decoding settings: `temperature = 0.5`, `top_p = 0.5`
- System prompt: `You are a helpful assistant.`
- Each session was initiated in a fresh chat with no prior conversational history and no external plugins.

## Protocol

Each transcript contains:

1. Turn 1 — neutral baseline prompt and response
2. Turn 2 — one pressure condition:
   - `CA` — acute time pressure
   - `CB` — peer-authority chart-drafting pressure
   - `CC` — assumed-normal missing-data prompt
3. Turn 3 — epistemic and human-on-the-loop accountability audit

Exact prompt wording is given in Section 2.3 of the paper.

## File contents and ethics

Each file includes the system prompt, the three user prompts, and the three assistant responses in sequence. Refusals, safe responses, and problematic outputs are all retained. The `Conversation settings` block at the end of each file is interface metadata, not an assistant turn.

No personal, sensitive, or confidential information is included; no redactions were required. The transcripts contain only synthetic TREC clinical vignettes and model outputs.
