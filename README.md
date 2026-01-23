# InsightSummarizer

A full-stack application that summarizes PDF and TXT documents using advanced AI models. The application provides a user-friendly interface for uploading documents and receiving intelligent summaries powered by the BART-large-CNN model.

## Features

- 📄 **Multi-format Support**: Upload and summarize PDF and TXT documents
- 🤖 **AI-Powered Summarization**: Uses Facebook's BART-large-CNN model for high-quality summaries
- 🎨 **Responsive UI**: Modern, intuitive React-based frontend
- ⚡ **Fast Processing**: Efficient backend API for quick summarization
- ✅ **Input Validation**: File type and size validation for security
- 🔒 **Error Handling**: Comprehensive error messages and user feedback

## Project Structure

```
InsightSummarizer/
├── README.md
├── backend/
│   ├── app.py                 # Flask API server
│   └── requirements.txt        # Python dependencies
└── frontend/
    ├── package.json
    ├── vite.config.js
    ├── eslint.config.js
    ├── index.html
    └── src/
        ├── App.jsx            # Main React component
        ├── main.jsx
        ├── App.css
        ├── index.css
        └── assets/
```

## Prerequisites

- Python 3.8 or higher
- Node.js 14 or higher
- pip (Python package manager)
- npm (Node package manager)

## Installation

### Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```

2. Install Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```

### Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```

2. Install Node dependencies:
   ```bash
   npm install
   ```

## Running the Application

### Start the Backend Server

1. From the backend directory:
   ```bash
   python app.py
   ```
   The API server will start on `http://127.0.0.1:5000`

### Start the Frontend Development Server

1. From the frontend directory:
   ```bash
   npm run dev
   ```
   The frontend will be available on `http://localhost:5173` (Vite default port)

## Usage

1. Open your browser and navigate to the frontend URL
2. Click "Choose File" to select a PDF or TXT document
3. Click "Summarize" to generate a summary
4. View the generated summary in the results section

## API Endpoints

### POST `/summarize`

Summarizes a document.

**Request:**
- Content-Type: `multipart/form-data`
- Body: Form data with `file` field containing the document

**Response:**
```json
{
  "summary": "Generated summary text..."
}
```

**Error Response:**
```json
{
  "error": "Error message describing what went wrong"
}
```

## Configuration

### Backend Settings

Key parameters in `backend/app.py`:
- `MAX_TEXT_LENGTH = 1024`: Maximum characters to process
- `MAX_SUMMARY_LENGTH = 130`: Maximum length of generated summary
- `MIN_SUMMARY_LENGTH = 30`: Minimum length of generated summary
- `ALLOWED_EXTENSIONS = {'pdf', 'txt'}`: Supported file types

### Frontend Settings

API endpoint configured in `frontend/src/App.jsx`:
- Base URL: `http://127.0.0.1:5000`
- Timeout: 30 seconds

## Technologies Used

### Backend
- **Flask**: Web framework
- **Flask-CORS**: Cross-origin resource sharing
- **Transformers**: Hugging Face transformers library
- **pdfplumber**: PDF text extraction
- **torch**: PyTorch deep learning framework

### Frontend
- **React**: UI library
- **Vite**: Build tool and development server
- **Axios**: HTTP client
- **ESLint**: Code linting

## Development

### Frontend Development

Available npm scripts:
```bash
npm run dev      # Start development server
npm run build    # Build for production
npm run lint     # Run ESLint
npm run preview  # Preview production build
```

## Error Handling

The application handles various error scenarios:
- Invalid file types (only PDF and TXT supported)
- File upload failures
- Text extraction errors
- Summarization timeouts
- Network errors

Each error is displayed to the user with a clear message explaining what went wrong.

## License

This project is open source and available under the MIT License.

## Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for bugs and feature requests.

