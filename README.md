# LLM-Twin-Project
celebrity-llm-twin/
│
├── data/
│   ├── raw/
│   │   ├── interviews.json        # Raw interview transcripts
│   │   ├── tweets.csv             # Social media posts
│   │   └── quotes.txt             # Famous quotes
│   └── processed/
│       └── chunks.json            # Processed text chunks
│
├── src/
│   ├── __init__.py
│   ├── config.py                  # Settings & API keys
│   ├── data_ingestion.py          # Load & preprocess data
│   ├── embeddings.py              # Generate embeddings
│   ├── vector_store.py            # Qdrant operations
│   ├── rag_chain.py               # LangChain RAG setup
│   ├── fine_tuning.py             # LLaMA-2 fine-tuning script
│   └── chat.py                    # Main chat interface
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_fine_tuning.ipynb
│   └── 03_rag_testing.ipynb
│
├── prompts/
│   └── celebrity_prompt.txt       # System prompt template
│
├── models/
│   └── llama2-celebrity-lora/     # Fine-tuned adapter weights
│
├── requirements.txt
├── docker-compose.yml             # Qdrant container
└── README.md
