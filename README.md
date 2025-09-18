# AskME - AI-Powered Q&A Application

AskME is a modern web application that leverages Google's Gemini AI to provide intelligent question-answering capabilities. Built with a React frontend and Django backend, it offers a seamless user experience for interacting with AI-powered conversations.

## 🌟 Features

- **AI-Powered Chat**: Interact with Google's Gemini AI for intelligent responses
- **Modern UI**: Built with React and Shadcn UI components
- **Responsive Design**: Works on desktop and mobile devices
- **RESTful API**: Django REST framework powers the backend
- **Secure**: JWT-based authentication (if implemented)

## 🚀 Tech Stack

### Frontend
- **Framework**: React 18 with TypeScript
- **Build Tool**: Vite
- **Styling**: TailwindCSS with Shadcn UI components
- **State Management**: React Context API
- **HTTP Client**: Axios
- **Form Handling**: React Hook Form
- **Icons**: Lucide React

### Backend
- **Framework**: Django
- **REST Framework**: Django REST framework
- **Database**: SQLite (can be configured for PostgreSQL/MySQL)
- **AI Integration**: Google Gemini AI SDK
- **Authentication**: JWT (if implemented)

## 🛠️ Prerequisites

- Node.js 16+ and npm/yarn
- Python 3.9+
- Google Gemini API key

## 🚀 Getting Started

### Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```

2. Create and activate a virtual environment:
   ```bash
   python -m venv env
   source env/bin/activate  # On Windows: env\Scripts\activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Set up environment variables:
   Create a `.env` file in the backend directory with:
   ```
   GEMINI_API_KEY=your_gemini_api_key_here
   SECRET_KEY=your_django_secret_key
   DEBUG=True
   ```

5. Run migrations:
   ```bash
   python manage.py migrate
   ```

6. Start the development server:
   ```bash
   python manage.py runserver
   ```

### Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd frontend/askME
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

4. Open your browser and visit `http://localhost:5173`

## 📂 Project Structure

```
askME/
├── backend/               # Django backend
│   ├── askMe/            # Django project config
│   ├── chat_app/         # Main app
│   │   ├── migrations/   # Database migrations
│   │   ├── __init__.py
│   │   ├── admin.py      # Admin interface
│   │   ├── apps.py       # App config
│   │   ├── models.py     # Database models
│   │   ├── serializers.py # API serializers
│   │   ├── urls.py       # App URLs
│   │   └── views.py      # API views
│   ├── manage.py
│   └── requirements.txt
│
└── frontend/             # React frontend
    └── askME/
        ├── public/       # Static files
        └── src/
            ├── assets/   # Images, fonts, etc.
            ├── components/ # Reusable components
            ├── hooks/    # Custom React hooks
            ├── lib/      # Utility functions
            ├── pages/    # Page components
            ├── App.tsx   # Main app component
            └── main.tsx  # Entry point
```

## 🌐 API Endpoints

- `POST /api/chat/` - Send a message to the AI
- `GET /api/chat/` - Get chat history (if implemented)

## 🔧 Environment Variables

### Backend
- `GEMINI_API_KEY`: Your Google Gemini API key
- `SECRET_KEY`: Django secret key
- `DEBUG`: Set to `True` for development
- `ALLOWED_HOSTS`: Comma-separated list of allowed hosts

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Google Gemini AI](https://ai.google.dev/)
- [Django](https://www.djangoproject.com/)
- [React](https://reactjs.org/)
- [Shadcn UI](https://ui.shadcn.com/)
- [Vite](https://vitejs.dev/)

---

Happy Coding !
