# When does agent memory become a storage problem?

Syed Ikramuddin, M.Sc. HPC & Quantum Computing, TH Deggendorf  
Topic 01: Scaling limits of agent memory · 5 November 2026

## 1. Topic

I chose agent memory. Most papers test memory systems with one conversation and an index that fits easily in RAM, so the LLM calls dominate and storage looks irrelevant. Real services have thousands of agents sharing one store. I want to find the point where storage starts to matter. It also fits my background in cloud infrastructure and HPC.

## 2. Research question

In a Mem0-style system with a local 8B model, at what index-to-RAM ratio and number of concurrent agents does storage take more time than the LLM in one agent step?

## 3. Hypothesis

I think storage stays below 10% of step time while the index fits in RAM, because in-memory search takes under a millisecond and the LLM calls take 1.5 to 3 seconds. On local NVMe it should stay below 25% even when the index is 10 times bigger than RAM. On network storage it should pass 50% once the index is about twice the RAM and 64 or more agents run at the same time, because each random read is slow and agents wait for each other.

I am wrong if storage takes more than 25% while everything fits in RAM (then writes are the real problem), or if network storage stays below 25% at 4 times RAM with 64 agents.

## 4. Related work

- Mem0 (arXiv:2504.19413): about 1.4 s p95 latency on LoCoMo vs 17 s for full context, but only at small scale.
- A-MEM (arXiv:2502.12110): retrieval stays fast up to 1M memories, all in RAM.
- Zep / Graphiti (arXiv:2501.13956): graph memory on Neo4j, end-to-end latency only.
- MemGPT / Letta (arXiv:2310.08560): treats context like OS virtual memory, measures quality not speed.
- LongMemEval (arXiv:2410.10813): 500 questions with histories that can grow to about 500 sessions. My main workload.
- LoCoMo (arXiv:2402.17753): small dialogues, used as a sanity check.
- Wolff & Bennati (arXiv:2601.07978): mem0 vs Graphiti cost and speed, closest to my work but small scale.
- DiskANN (NeurIPS 2019): 1B vectors served from SSD in under 3 ms, but never inside an agent loop.

Memory papers measure the whole agent at small scale. Index papers measure large scale without the agent. I want to measure both together.

## 5. Method

I run Mem0 with an 8B model on vLLM and compare four storage setups: Qdrant in RAM, Qdrant on local NVMe, Qdrant on network storage, and Milvus with DiskANN. I limit RAM with cgroups so I can test different index-to-RAM ratios without huge data. Real LongMemEval agents run against an index filled with real chat embeddings up to 100M memories, with 1 to 128 agents at once. I record the time of every stage in a step, latency, disk I/O (eBPF, blktrace) and answer accuracy.

This scale is realistic. One memory is about 4 KB, so a 256 GB node holds about 6,400 agents with 10,000 memories each. A bigger service will not fit in RAM.

## 6. Plan to May

- November: setup and first time breakdown of one step
- December: RAM vs NVMe tests
- January: network storage and many agents, first threshold map
- February: compare index types and check accuracy
- March: test heavy writes
- April: faster models and draft report
- May: final results and presentation

## 7. Resources

One A100 or H100 for about 800 to 1,000 GPU hours, 1 or 2 nodes with 256 to 512 GB RAM, about 2 TB local NVMe and 5 TB network storage, up to €100 for API calls, and root on one node for tracing.

## 8. Risks and fallback

If I get no root access, I trace on a lab machine. If there is no local NVMe, I compare network storage with RAM only. If shared storage is noisy, I repeat runs and report variance. If storage never becomes the bottleneck, that is still a result: I report the minimum RAM per agent before storage matters.
