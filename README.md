# AI-BASED-CROP-DISEASE-DETECTION-SYSTEM
# 🌱 AI-Based Crop Health and Disease Detection

An AI-powered Django web application that helps farmers identify crop diseases from leaf images. The system allows users to upload crop leaf images, receive disease predictions, view severity and treatment recommendations, maintain prediction history, and receive weather-based crop risk alerts.

## 🚀 Features

- 👤 User registration, login, and logout
- 📷 Crop leaf image upload
- 🤖 AI-based crop disease prediction
- 🖼️ Image preprocessing using OpenCV
- 🧠 CNN model inference using TensorFlow or PyTorch
- 📊 Disease severity estimation
- 💊 Treatment recommendations
- 🗂️ Prediction history stored in SQLite3
- 🌦️ Weather-based crop risk alerts using OpenWeatherMap
- 📱 Responsive web interface
- 🎨 Tailwind CSS frontend
- 🐳 Docker support
- ⚙️ Gunicorn production server configuration

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Django 5.2.10 | Web framework |
| OpenCV | Image preprocessing |
| TensorFlow / PyTorch | AI/ML disease detection |
| Pillow | Image processing |
| NumPy | Numerical operations |
| SQLite3 | Database |
| Tailwind CSS | Frontend styling |
| OpenWeatherMap API | Weather risk information |
| Gunicorn | Production WSGI server |
| Docker | Containerization |

## 📁 Project Structure

```text
PlantDieases/
├── manage.py
├── db.sqlite3
├── media/
│   └── uploaded images
├── detection/
│   ├── migrations/
│   ├── templates/
│   │   └── detection/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── forms.py
│   ├── ai_model.py
│   └── admin.py
├── PlantDieases/
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── Dockerfile
├── docker-compose.yml
├── docker-entrypoint.sh
├── requirements.txt
├── manage.py
└── README.md
```

## 💻 Local Installation

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
cd YOUR-REPOSITORY
```

Replace `YOUR-USERNAME` and `YOUR-REPOSITORY` with your GitHub username and repository name.

### 2. Create a virtual environment

#### Windows

```powershell
python -m venv venv
venv\Scripts\activate
```

#### Linux / macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

The project requirements include Django, Gunicorn, Pillow, OpenCV, NumPy, and ReportLab. The ML backend can be added according to the model being used.

### 4. Apply database migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### 5. Create an administrator account

```bash
python manage.py createsuperuser
```

Follow the terminal instructions to create the Django admin account.

### 6. Configure the weather API

If weather-based risk alerts are enabled, configure your OpenWeatherMap API key as an environment variable.

#### Windows PowerShell

```powershell
$env:OPENWEATHER_API_KEY="YOUR_API_KEY"
```

#### Linux / macOS

```bash
export OPENWEATHER_API_KEY="YOUR_API_KEY"
```

Do not commit API keys or other secrets to GitHub.

### 7. Add the trained AI model

Place the trained model in the location expected by the application's AI model loader.

Typical model formats include:

```text
model.h5
```

for TensorFlow/Keras, or

```text
model.pth
```

for PyTorch.

If a trained model is not included, the application can use its fallback prediction behavior described in the project implementation.

### 8. Run the Django server

```bash
python manage.py runserver
```

Open:

```text
http://127.0.0.1:8000/
```

## 🐳 Run with Docker

This project includes Docker configuration.

### Build the Docker image

```bash
docker build -t crop-app .
```

### Run the container

```bash
docker run -p 8000:8000 crop-app
```

Then open:

```text
http://127.0.0.1:8000/
```

### Run using Docker Compose

The recommended development method is:

```bash
docker compose up --build
```

The Docker Compose configuration exposes the application on port `8000`.

## 🔄 Docker Data Persistence

The Docker setup mounts the media directory and SQLite database so uploaded files and database data can persist outside the container.

```bash
docker run -p 8000:8000 \
  -v $(pwd)/media:/vol/web/media \
  -v $(pwd)/db.sqlite3:/app/db.sqlite3 \
  crop-app
```

The Docker entrypoint automatically runs database migrations and collects static files when the container starts.

## 📷 How to Use

1. Register a new account or log in.
2. Open the crop leaf image upload page.
3. Upload a clear image of the affected crop leaf.
4. Submit the image for analysis.
5. View the predicted disease.
6. Check the estimated severity.
7. View the recommended treatment information.
8. Check previous predictions from the history section.
9. View weather-related crop risk information when configured.

## 🧠 AI Disease Detection

The application is designed to use a CNN-based machine learning model for crop disease classification.

The general workflow is:

```text
Crop Leaf Image
       ↓
Image Upload
       ↓
Image Preprocessing
       ↓
AI / CNN Model
       ↓
Disease Classification
       ↓
Severity Estimation
       ↓
Treatment Recommendation
       ↓
Result Display
```

## 🌦️ Weather Risk Alerts

The application can use weather information to provide crop risk alerts.

```text
OpenWeatherMap API
        ↓
Weather Data
        ↓
Risk Analysis
        ↓
Crop Risk Alert
        ↓
Displayed on Dashboard
```

An OpenWeatherMap API key is required for weather functionality.

## 📊 Prediction History

Prediction results are stored in the application's SQLite database. Users can view their previous predictions through the History section.

The dashboard can provide information such as:

- Total predictions
- Latest detected disease
- Disease severity
- Risk alerts
- Previous prediction records

## 🔐 Security Notes

Before making the repository public:

- Do not upload API keys.
- Do not upload passwords or secret credentials.
- Do not commit `.env` files.
- Use environment variables for sensitive configuration.
- Review `settings.py` before deploying to production.
- Set `DEBUG=False` in production.
- Configure proper `ALLOWED_HOSTS`.
- Use a production database for large-scale deployment.

## 🧪 Troubleshooting

### OpenCV / NumPy error

If you encounter a NumPy ABI or OpenCV compatibility problem, ensure that the NumPy version is compatible with the installed OpenCV package.

This project uses:

```text
numpy<2
```

### Django is not recognized

Make sure the virtual environment is activated:

```powershell
venv\Scripts\activate
```

Then install the requirements:

```bash
pip install -r requirements.txt
```

### Database problems

Run:

```bash
python manage.py migrate
```

### Docker build problems

Make sure these files are present in the project root:

```text
Dockerfile
docker-compose.yml
docker-entrypoint.sh
requirements.txt
manage.py
```

## 🔮 Future Enhancements

- 🌾 Support for more crop species
- 🦠 Detection of additional crop diseases
- 📱 Mobile application
- ☁️ Cloud deployment
- 📈 Advanced disease analytics
- 🛰️ Integration with satellite or remote-sensing data
- 🌡️ More advanced weather-based disease prediction
- 🔔 Real-time farmer notifications
- 🧠 Improved deep-learning models
- 🗺️ Location-based crop risk analysis

## 👨‍💻 Project Purpose

This project demonstrates the integration of:

- Artificial Intelligence
- Machine Learning
- Computer Vision
- Web Development
- Image Processing
- Weather APIs
- Database Management
- Docker Containerization

The goal is to provide a simple digital tool that can assist farmers in identifying crop diseases at an early stage and accessing relevant treatment information.

## 📜 License

This project is intended for educational and research purposes. Add an appropriate open-source license to the repository if you plan to distribute the project publicly.

## ⭐ Support

If you find this project useful, consider giving the repository a ⭐ on GitHub.


