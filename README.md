# 🎯 Resume-Job Description Matching with NLP

A production-ready **Google Colab notebook** that implements a comprehensive NLP pipeline for intelligent resume-job description matching using advanced machine learning techniques.

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)
![Colab](https://img.shields.io/badge/Colab-Ready-orange.svg)
![NLP](https://img.shields.io/badge/NLP-Production--Ready-red.svg)

## 🚀 Features

### Core Capabilities
- 🔍 **Advanced Keyword Extraction** using KeyBERT and spaCy
- 🧠 **Semantic Similarity Analysis** with Sentence Transformers
- 📊 **Intelligent Match Scoring** (keyword overlap + semantic similarity)
- 📄 **PDF Resume Processing** (PyMuPDF + pdfplumber)
- 🎯 **Resume Section Parsing** (Skills, Experience, Education)
- 📈 **Comprehensive Visualizations** and reporting

### Technical Highlights
- **Production-ready architecture** with modular components
- **Batch processing** for multiple resume-job combinations  
- **Configurable weights** for keyword vs semantic matching
- **Skill gap analysis** with actionable recommendations
- **Performance evaluation** and optimization metrics

## 📁 Project Structure

```
resume-parser/
├── resume_job_matching_nlp.ipynb    # Main Colab notebook
├── README.md                        # This file
└── sample_data/                     # Sample resumes and job descriptions
```

## 🛠️ Tech Stack

| Component | Technology | Purpose |
|-----------|------------|---------|
| **NLP Processing** | spaCy, NLTK | Text preprocessing, entity extraction |
| **Keyword Extraction** | KeyBERT | Advanced keyword identification |
| **Semantic Analysis** | Sentence Transformers | Semantic similarity computation |
| **Machine Learning** | scikit-learn | Cosine similarity, TF-IDF |
| **PDF Processing** | PyMuPDF, pdfplumber | Text extraction from PDFs |
| **Visualization** | Matplotlib, Seaborn, Plotly | Charts and analytics |
| **Data Processing** | Pandas, NumPy | Data manipulation |

## 🚀 Quick Start

### Option 1: Google Colab (Recommended)
1. **Open in Colab**: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yourusername/resume-parser/blob/main/resume_job_matching_nlp.ipynb)

2. **Run the setup cells** to install dependencies automatically

3. **Execute the pipeline** with sample data included

### Option 2: Local Setup
```bash
# Clone the repository
git clone https://github.com/yourusername/resume-parser.git
cd resume-parser

# Install dependencies
pip install spacy scikit-learn transformers sentence-transformers
pip install keybert PyMuPDF pdfplumber matplotlib seaborn plotly wordcloud
pip install pandas numpy nltk

# Download spaCy model
python -m spacy download en_core_web_sm

# Open Jupyter notebook
jupyter notebook resume_job_matching_nlp.ipynb
```

## 💡 Usage Examples

### Single Resume Analysis
```python
# Initialize the pipeline
pipeline = ResumeJobMatchingPipeline()

# Analyze single resume-job match
result = pipeline.analyze_single_match(
    job_description="Your job description here...",
    resume_input="Your resume text here...",
    job_title="Senior Data Scientist",
    generate_report=True
)

print(f"Match Score: {result.overall_match_percentage:.1f}%")
```

### Batch Processing
```python
# Analyze multiple combinations
job_descriptions = {
    "data_scientist": "Data scientist job description...",
    "software_engineer": "Software engineer job description..."
}

resumes = {
    "candidate_1": "Resume text 1...",
    "candidate_2": "Resume text 2..."
}

results = pipeline.batch_analyze(job_descriptions, resumes)
```

### PDF Resume Processing
```python
# Process PDF resume
result = pipeline.analyze_single_match(
    job_description="Job description...",
    resume_input="/path/to/resume.pdf",
    is_pdf_path=True
)
```

## 📊 Sample Output

The pipeline provides comprehensive analysis including:

### Match Metrics
- **Overall Match Score**: 75.8%
- **Keyword Match**: 68.2%  
- **Semantic Match**: 82.1%

### Detailed Analysis
- ✅ **Matched Keywords**: python, machine learning, data analysis
- ❌ **Missing Skills**: docker, kubernetes, aws
- 📋 **Resume Sections**: Skills, Experience, Education parsed
- 💡 **Recommendations**: Focus on cloud technologies

### Visualizations
- 📊 Match score breakdowns and distributions
- 🔥 Skill coverage heatmaps
- ☁️ Keyword frequency word clouds
- 📈 Performance analytics dashboards

## 🎯 Key Components

### 1. Text Preprocessing (`TextPreprocessor`)
- Text cleaning and normalization
- Technical skill extraction
- Named entity recognition
- Tokenization and lemmatization

### 2. PDF Processing (`PDFResumeParser`)
- Multi-library approach (PyMuPDF + pdfplumber)
- Robust text extraction
- Format handling and validation

### 3. Keyword Extraction (`KeywordExtractor`)
- KeyBERT-based keyword identification
- Skill categorization (programming, cloud, databases, etc.)
- Experience and education parsing

### 4. Semantic Analysis (`SemanticSimilarityAnalyzer`)
- Sentence transformer embeddings
- Cosine similarity computation
- Semantic skill matching

### 5. Matching Engine (`ResumeJobMatcher`)
- Weighted scoring algorithm
- Skill gap analysis
- Recommendation generation

### 6. Visualization (`MatchVisualizationDashboard`)
- Comprehensive reporting
- Interactive visualizations
- Performance metrics

## 🔧 Configuration Options

```python
# Customize matching weights
pipeline = ResumeJobMatchingPipeline(
    keyword_weight=0.4,      # Keyword matching importance
    semantic_weight=0.6,     # Semantic similarity importance
    enable_visualizations=True
)

# Configure similarity thresholds
matcher = ResumeJobMatcher(
    similarity_threshold=0.5,  # Minimum semantic similarity
    min_keyword_matches=3      # Minimum keyword matches
)
```

## 📈 Performance Metrics

The system includes comprehensive evaluation:

- **Accuracy Analysis**: Match score distributions and correlations
- **Component Performance**: Keyword vs semantic effectiveness  
- **Quality Assessment**: High/medium/low match categorization
- **Domain Validation**: Cross-domain matching verification

## 🎓 Sample Data

Included sample datasets:

### Job Descriptions (3)
- **Data Scientist**: ML, Python, statistics focus
- **Software Engineer**: Full-stack development  
- **Marketing Manager**: Digital marketing, analytics

### Resumes (3)
- **Data Scientist Resume**: 6 years experience, PhD
- **Software Engineer Resume**: 4 years full-stack
- **Marketing Manager Resume**: 5 years digital marketing

## 🛡️ Production Considerations

### Performance Optimization
- **Model Caching**: Cache transformer embeddings
- **Batch Processing**: Efficient multi-document analysis
- **Memory Management**: Optimized for large-scale processing

### Error Handling
- **PDF Processing**: Fallback extraction methods
- **Text Validation**: Input sanitization and validation
- **Graceful Failures**: Comprehensive error reporting

### Security & Privacy
- **Data Sanitization**: Remove PII from processing
- **Rate Limiting**: Control API usage
- **Secure Processing**: Temporary file handling

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🔮 Future Enhancements

- [ ] **Multi-language Support**: Resume parsing in multiple languages
- [ ] **Deep Learning Models**: Custom transformer fine-tuning
- [ ] **API Integration**: REST API for production deployment
- [ ] **Database Integration**: Resume storage and retrieval
- [ ] **Real-time Processing**: Streaming analysis capabilities
- [ ] **Advanced Analytics**: ML-powered insights and predictions

## 📞 Support

For questions, issues, or contributions:

- 🐛 **Bug Reports**: [GitHub Issues](https://github.com/yourusername/resume-parser/issues)
- 💡 **Feature Requests**: [GitHub Discussions](https://github.com/yourusername/resume-parser/discussions)
- 📧 **Contact**: your.email@example.com

## ⭐ Acknowledgments

- **spaCy** team for excellent NLP capabilities
- **Sentence Transformers** for semantic similarity models
- **KeyBERT** for advanced keyword extraction
- **Google Colab** for accessible ML platform

---

<div align="center">
  
**Made with ❤️ for the NLP and HR Tech community**

⭐ Star this repo if you find it helpful!

</div>