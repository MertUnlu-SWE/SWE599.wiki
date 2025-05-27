## Functional Requirements

1. **Literature Analysis Module**  
   - The system shall review and summarize post-2023 deepfake generation methods, particularly focusing on GANs, diffusion-based models, and multimodal synthesis architectures.

2. **Face Swapping Engine**  
   - The system shall employ a GAN-based face swapping model (SimSwap) to transfer the identity of a source face image onto a target video, generating a deepfake output.

3. **Evaluation Metrics Collector**  
   - The system shall compute visual similarity metrics including:
     - Structural Similarity Index (SSIM)
     - Peak Signal-to-Noise Ratio (PSNR)
     - Learned Perceptual Image Patch Similarity (LPIPS)
   - The system shall measure identity preservation via cosine similarity using ArcFace embeddings.
   - The system shall log processing performance metrics such as:
     - Frame-per-second (FPS) rate
     - Total runtime
   - The system shall compute the face detection rate throughout each video.

4. **Video Processing Workflow**  
   - The system shall process all frames in a target video and apply identity embedding using SimSwap.  
   - The output video and metric logs shall be saved accordingly.

5. **Qualitative Analysis Support**  
   - The system shall allow for visual analysis of artifacts, including:
     - Ghosting
     - Lip-sync mismatches
     - Identity blending errors  
   - Heatmaps and visual frame comparisons shall be generated for reporting purposes.

---

## Non-Functional Requirements

1. **Performance Constraints**  
   - The system should operate with an FPS ranging between 0.3 and 1.6 under GPU-accelerated conditions.  
   - Real-time generation is not mandatory but desirable for future work.

2. **Accuracy Expectations**  
   - The system should achieve:
     - SSIM values above 0.92  
     - PSNR above 30 dB for visual fidelity  
   - Face recognition accuracy should remain above 0.25 in stable source-target configurations.

3. **Scalability**  
   - The system shall support identity swapping across various identity pairs and video types without requiring retraining or model adjustments.

4. **Usability and Flexibility**  
   - The implementation should enable scriptable experimentation by supporting easily adjustable parameters and modular metric logging.

5. **Ethical Considerations**  
   - The generated videos must be explicitly labeled as synthetic and used exclusively for academic or research purposes.  
   - All outputs must comply with ethical guidelines in AI media synthesis.
