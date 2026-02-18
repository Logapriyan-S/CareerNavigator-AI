🚀 CareerNavigator-AI
An AI-powered full-stack career guidance platform that analyzes user skills and intelligently recommends optimal career paths with detailed skill gap insights and improvement roadmaps.

🌟 Overview
CareerNavigator-AI is designed to help students and professionals:


Identify suitable career roles based on their skills


Understand their skill alignment percentage


Detect missing skills for target roles


Receive structured improvement suggestions


The platform combines a modern React frontend with a Django backend and AI-based skill analysis engine.

🧠 Key Features


🔍 AI-based Skill Extraction


📊 Skill Alignment Percentage Calculation


🎯 Role Recommendation System


📈 Skill Gap Analyzer


🛠 Tool & Technical Skill Matching


🧩 Soft Skill Evaluation


⚡ Fast React + Vite Frontend


🔐 Django REST Backend



🏗️ Tech Stack
Frontend


React (Vite)


Tailwind CSS


Axios


Backend


Django


Django REST Framework


Python


AI / Logic Layer


Skill extraction engine


Skill mapper


Gap analyzer


Alignment scoring algorithm



🧮 How It Works


User enters skills.


Backend processes skills through:


Skill extractor


Role data mapper


Gap analyzer




System calculates weighted alignment score.


Returns:


Best matching roles


Missing skills


Improvement suggestions





📂 Project Structure
CareerNavigator-AI/
│
├── career_navigator/     # Django backend
│   ├── navigator/
│   └── services/         # AI logic modules
│
├── src/                  # React frontend
├── node_modules/
├── venv/
├── package.json
├── requirements.txt


⚙️ Setup Instructions
Backend Setup
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python manage.py runserver

Frontend Setup
npm install
npm run dev


🎯 Use Cases


College students exploring career paths


Career switchers evaluating alignment


Placement preparation


Skill gap analysis before interviews



🚀 Future Improvements


Resume upload with automatic skill extraction


Embedding-based semantic skill matching


Live job market data integration


Admin dashboard for analytics


Cloud deployment






🏆 A hackathon-winning version


📈 A version that sounds like a funded SaaS product


Tell me which vibe you want 😎
