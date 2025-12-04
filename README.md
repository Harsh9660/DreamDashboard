# DreamBoard - AI-Powered Video Production Tool

DreamBoard is a comprehensive tool for quick storyboarding and end-to-end video production, powered by Google's Vertex AI (Gemini, Imagen, and Veo).

## Features

- 🎨 **Text-to-Image Generation** - Create stunning images with Imagen
- 🎬 **Text-to-Video Generation** - Generate videos from text with Veo
- 🖼️ **Image-to-Image Transformation** - Transform existing images
- 📹 **Image-to-Video Animation** - Animate static images into videos
- 💡 **Ad Brainstorming** - Generate creative campaign ideas with Gemini
- ✨ **AI Prompt Enhancement** - Automatically improve your prompts
- 🎨 **Brand Guidelines Enforcement** - Apply brand identity to all generations
- 📋 **Storyboard Management** - Organize your video projects
- 📚 **Asset Library** - Manage all generated content

## Tech Stack

### Backend
- **FastAPI** - Modern Python web framework
- **Vertex AI** - Google's AI platform
  - Gemini 1.5 Flash - Text generation
  - Imagen - Image generation
  - Veo - Video generation
- **Pydantic** - Data validation
- **Python 3.8+**

### Frontend
- **React 18** - UI library
- **TypeScript** - Type safety
- **Vite** - Build tool
- **Tailwind CSS** - Styling
- **React Router** - Navigation
- **TanStack Query** - Data fetching
- **Framer Motion** - Animations
- **Axios** - HTTP client

## Prerequisites

1. **Google Cloud Project** with Vertex AI enabled
2. **Python 3.8+**
3. **Node.js 18+**
4. **Google Cloud credentials** configured

## Setup

### 1. Google Cloud Setup

```bash
# Install Google Cloud SDK
# https://cloud.google.com/sdk/docs/install

# Authenticate
gcloud auth application-default login

# Set your project
gcloud config set project YOUR_PROJECT_ID

# Enable required APIs
gcloud services enable aiplatform.googleapis.com
gcloud services enable storage.googleapis.com
```

### 2. Backend Setup

```bash
cd backend

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Configure environment variables
# Edit .env file with your PROJECT_ID
nano .env

# Run the backend
python main.py
```

The backend will start on `http://localhost:8080`

### 3. Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Run the development server
npm run dev
```

The frontend will start on `http://localhost:5173`

## Configuration

### Backend (.env)

```env
PROJECT_ID=your-gcp-project-id
LOCATION=us-central1
GOOGLE_APPLICATION_CREDENTIALS=/path/to/credentials.json
PORT=8080
DEBUG=true

# Feature Flags
ENABLE_PROMPT_ENHANCEMENT=true
ENABLE_BRAND_ENFORCEMENT=true
ENABLE_VIDEO_GENERATION=true
```

### Frontend (.env)

```env
VITE_API_URL=http://localhost:8080
```

## Usage

### 1. Create Brand Guidelines
- Navigate to **Brand** page
- Click "New Brand"
- Set brand colors, style keywords, and tone
- Upload logo (optional)

### 2. Brainstorm Ideas
- Go to **Brainstorm** page
- Enter campaign topic
- Select brand guidelines (optional)
- Generate creative ideas with AI

### 3. Generate Assets
- Use the generation endpoints:
  - Text-to-Image
  - Text-to-Video
  - Image-to-Image
  - Image-to-Video
- Apply brand guidelines automatically
- View all assets in the Asset Library

### 4. Create Storyboards
- Navigate to **Storyboard** page
- Create a new project
- Add scenes
- Generate assets for each scene
- Organize your video production

## API Documentation

Once the backend is running, visit:
- **Swagger UI**: http://localhost:8080/docs
- **ReDoc**: http://localhost:8080/redoc

## Project Structure

```
dreamboard/
├── backend/
│   ├── main.py              # FastAPI application
│   ├── config.py            # Configuration
│   ├── models.py            # Data models
│   ├── database.py          # In-memory database
│   ├── services/            # AI services
│   │   ├── gemini_service.py
│   │   ├── imagen_service.py
│   │   └── veo_service.py
│   ├── routes/              # API routes
│   │   ├── generation.py
│   │   ├── projects.py
│   │   ├── brand.py
│   │   └── assets.py
│   └── storage/             # Generated files
│       ├── images/
│       ├── videos/
│       └── brand_assets/
├── frontend/
│   ├── src/
│   │   ├── api/             # API client
│   │   ├── components/      # React components
│   │   ├── pages/           # Page components
│   │   ├── types/           # TypeScript types
│   │   ├── App.tsx
│   │   └── main.tsx
│   ├── public/
│   └── package.json
└── README.md
```

## Development

### Backend Development

```bash
cd backend
source venv/bin/activate
python main.py
```

### Frontend Development

```bash
cd frontend
npm run dev
```

### Building for Production

```bash
# Frontend
cd frontend
npm run build

# Backend
cd backend
# Deploy with your preferred method (Docker, Cloud Run, etc.)
```

## Troubleshooting

### Vertex AI Errors
- Ensure your GCP project has Vertex AI enabled
- Check that you're authenticated: `gcloud auth application-default login`
- Verify your project ID in `.env`

### Video Generation Not Available
- Veo may not be available in all regions
- Check the Vertex AI console for model availability
- Set `ENABLE_VIDEO_GENERATION=false` to disable

### CORS Errors
- Ensure backend CORS_ORIGINS includes your frontend URL
- Check that both servers are running

## Cost Considerations

- **Imagen**: ~$0.02-0.05 per image
- **Veo**: Video generation costs vary by duration
- **Gemini**: Text generation is relatively inexpensive

Consider implementing rate limiting and quotas for production use.

## License

MIT

## Support

For issues and questions, please open an issue on GitHub.

---

**Built with ❤️ using Google Vertex AI**
# DreamDashboard
