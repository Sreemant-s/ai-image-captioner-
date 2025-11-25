📘 README.md
🚀 AI Image Caption Generator (Cloud Run + Vertex AI)
📌 Overview

This project is built for the Build & Blog Marathon 2025.
It is an AI-powered application that generates natural language captions for uploaded images using Vertex AI Image Captioning Model, deployed on Google Cloud Run with a FastAPI backend.

The architecture is serverless, scalable, and cost-optimized.

🎯 Features

✔ Upload an image through API
✔ Automatically generate meaningful image captions
✔ Powered by Vertex AI Vision Models
✔ FastAPI backend (Python)
✔ Deployed using Docker + Cloud Run
✔ Lightweight, fast, and production-ready

🧩 High-Level Architecture
+----------------------+
|      Client / UI     |
|  (Uploads Image)     |
+----------+-----------+
           |
           v
+----------------------+
|      Cloud Run       |
|  FastAPI Container   |
+----------------------+
           |
           v
+------------------------------+
|       Vertex AI Vision       |
|   Image Captioning Model     |
+------------------------------+
           |
           v
+----------------------+
|   JSON Caption Out   |
+----------------------+

🛠️ Tech Stack

FastAPI (Python backend)

Vertex AI Vision (Image Captioning Model)

Google Cloud Run (Serverless deployment)

Docker (Containerization)

GitHub (Version control)

⚙️ Installation & Local Setup
1. Clone the Repository
git clone https://github.com/YOUR_USERNAME/ai-image-captioner.git
cd ai-image-captioner

2. Install Dependencies
pip install -r requirements.txt

3. Run the App Locally
uvicorn main:app --reload

🚀 Deployment (Cloud Run)
1. Build Docker Image
gcloud builds submit --tag gcr.io/PROJECT_ID/captioner

2. Deploy to Cloud Run
gcloud run deploy captioner \
  --image gcr.io/PROJECT_ID/captioner \
  --platform managed \
  --allow-unauthenticated

3. Get Public URL

Cloud Run will generate a public HTTPS URL for testing.

📡 API Endpoints
1. Health Check
GET /


Response:

{"message": "AI Image Captioner running!"}

2. Generate Caption
POST /caption


Upload image (PNG/JPG).
Response Example:

{
  "caption": "A brown dog playing on green grass."
}

📁 Sample Dataset / Artifacts Description

The project uses a small sample dataset (5–10 images) for testing categories like:

Animals

Landscapes

People

Food

Objects

These images help validate the accuracy of caption generation.

📝 Project Cover Image

You may include this cover in your blog/README:

File Path:
/mnt/data/A_2D_digital_graphic_design_banner_announces_Day_2.png

🧠 Learnings

Integrating Vertex AI with FastAPI

Serverless deployment using Cloud Run

Handling image data (base64 encoding)

Clean architectural planning

End-to-end cloud application lifecycle

🧪 Testing Instructions
Using Postman / Thunder Client

Select POST

Enter endpoint:

https://your-cloud-run-url/run/caption


Go to Body → Form-Data

Add key:

file → type: File → upload any image

Send request

Caption will appear in JSON response.

🏁 Conclusion

This project demonstrates a simple but powerful AI use case using Google Cloud Run and Vertex AI. It's scalable, serverless, and easy to extend into real-world applications like accessibility tools, content automation, e-commerce, and more.

📎 Author

Developed for Build & Blog Marathon 2025
By: Sreemant
