# Alireza Kanani

**AI Software Engineer** · Computer Vision & Edge AI · RAG pipelines on GCP

I build AI systems that run on real input: live camera streams and large document sets. Most of my work is what comes after the model: making it run in real time, and checking whether its output can be trusted.

## Featured: [ProofOfSight](https://github.com/Alirezanltv/proofofsight)

No alerts from an AI camera can mean nothing happened, or that the camera stopped seeing. I tested whether people pasted into security camera footage show where a detector misses real ones.

- **Setup:** 90 zones, 9 cameras, public footage, one detector. Pass rules written before the final cameras were scored.
- **Result:** detection of real and pasted people rose and fell together across zones (correlation 0.77).
- **Verdict:** inconclusive. One of five checks missed its limit: 94.1%, and 95% was needed.
- **Main limit:** person height alone already reaches 0.67, so the gain over a simple rule is small.

[Report](https://github.com/Alirezanltv/proofofsight/blob/main/REPORT.md) · [Rules set in advance](https://github.com/Alirezanltv/proofofsight/blob/main/PREREGISTRATION.md) · [Code](https://github.com/Alirezanltv/proofofsight)

## What I build

```mermaid
flowchart TB
  subgraph V["Video analytics"]
    direction LR
    A[Camera streams] --> B[Decode<br/>GStreamer] --> C[Detect<br/>TensorRT] --> D[Track<br/>DeepStream] --> E[Rules, alerts<br/>C++]
  end
  subgraph R["Document RAG"]
    direction LR
    F[Documents] --> G[Parse] --> H[Chunk and index] --> I[Retrieve] --> J[Answer with sources]
  end
  V ~~~ R
  style V fill:none,stroke:#8b949e
  style R fill:none,stroke:#8b949e
```

## Experience

| Role | Work |
|---|---|
| **AI engineer, RAG** (current, under NDA) | Document parsing, chunking, retrieval and evaluation on GCP |
| **Tech lead, video analytics** | Real-time video analytics in C++ with DeepStream and GStreamer |
| **Syna Company** (Oct 2023 – Mar 2025) | Model deployment on NVIDIA Jetson with DeepStream, C++ and Python |
| **MSc thesis** | CNN-based segmentation of industrial defects |

MSc in Electrical & Communication Engineering. Earlier projects: Persian handwriting OCR, optical-flow tracking on Raspberry Pi, 3D face reconstruction.

## Tools

| Area | What I use |
|---|---|
| **Languages** | C++, Python |
| **Video and edge** | DeepStream, GStreamer, TensorRT, CUDA, NVIDIA Jetson, OpenVINO |
| **Models** | PyTorch, ONNX, OpenCV, YOLO, SAM, Grounding DINO |
| **RAG** | GCP, document parsing, hybrid retrieval, retrieval evaluation (recall@k, MRR) |

## Contact

[LinkedIn](https://www.linkedin.com/in/alireza-kanani-b7323b1bb) · [alirezakanani.project@gmail.com](mailto:alirezakanani.project@gmail.com)
