# \# 50 Applied AI, Machine Learning \& Production GenAI Systems

# 

# An end-to-end engineering portfolio of \*\*50 self-contained, executable AI/ML systems\*\* progressing from classical statistical learning and custom PyTorch neural architectures to Hybrid RAG, ReAct agents, ONNX INT8 quantization, and containerized FastAPI microservices.

# 

# \## Engineering Progression

# 

# | Phase | Focus Area | Key Technologies \& Architectures | Builds |

# | :--- | :--- | :--- | :---: |

# | \*\*Phase 1\*\* | \*\*Tabular ML \& Explainability\*\* | Scikit-Learn Pipelines, SMOTE, XGBoost/LightGBM, PCA, SHAP | `01–10` |

# | \*\*Phase 2\*\* | \*\*Deep Learning \& Vision\*\* | Custom PyTorch Loops, CNNs, ResNet Transfer Learning, Autoencoders, Forecasting | `11–20` |

# | \*\*Phase 3\*\* | \*\*NLP \& Transformers\*\* | Word2Vec, DistilBERT, NER, Zero-Shot NLI, Seq2Seq, PEFT/LoRA, Multi-Head Attention | `21–30` |

# | \*\*Phase 4\*\* | \*\*GenAI, RAG \& Agents\*\* | FAISS, Recursive Chunking, Hybrid BM25+Dense RRF, Cross-Encoders, ReAct, RAG Eval | `31–40` |

# | \*\*Phase 5\*\* | \*\*MLOps \& Production\*\* | FastAPI, Gradio, MLflow, ONNX INT8, PSI Drift Monitoring, Docker, Pytest CI/CD, Guardrails | `41–50` |

# 

# \## Highlighted Production Systems

# \* \*\*Enterprise AI Copilot Microservice (`Build 50`):\*\* Combines semantic prompt-injection guardrails, PII redaction, dense semantic response caching, Hybrid BM25 + Vector RRF retrieval, and citation-grounded generation behind a Pydantic-validated FastAPI REST API.

# \* \*\*Two-Stage Hybrid Retrieval \& Evaluation Suite (`Builds 34, 35, 40`):\*\* Pairs lexical BM25 and `all-MiniLM-L6-v2` embeddings via Reciprocal Rank Fusion (RRF), re-ranks candidates with `ms-marco-MiniLM-L-6-v2` cross-encoders, and gates releases using NLI faithfulness scoring.

# \* \*\*CPU Inference Optimization \& Drift Pipeline (`Builds 44, 45, 46`):\*\* Exports PyTorch models to ONNX with dynamic INT8 quantization, monitors live feature drift via Population Stability Index (PSI) and KS-tests, and packages inference APIs into non-root Docker containers with automated Pytest CI/CD checks.



