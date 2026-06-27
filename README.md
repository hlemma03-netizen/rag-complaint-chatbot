Task 1
Loaded CFPB complaint dataset
Performed EDA
Analyzed complaint distribution
Analyzed narrative lengths
Removed missing narratives
Cleaned complaint text
Saved filtered dataset

Task 2
Created stratified sample (~12,000 complaints)
Applied RecursiveCharacterTextSplitter
chunk_size = 500
chunk_overlap = 50
Generated embeddings using all-MiniLM-L6-v2
Stored embeddings and metadata in ChromaDB
Verified semantic retrieval