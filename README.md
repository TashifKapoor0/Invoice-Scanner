📦 Product Invoice Scanner

AI-Powered Invoice Data Extraction with Voice Feedback & MongoDB Storage.

An intelligent Streamlit-based web application that automatically extracts structured data from product invoices (PDF/Image) using Google Gemini AI, performs GST calculations, and stores results securely in MongoDB.

🚀 Features
🔍 AI Invoice Data Extraction:
Extracts Seller & Buyer Details
Validates 15-digit GSTIN format
Extracts Product Items & HSN/SAC Codes
Detects Invoice Number, Date & PO Details
Handles multi-item invoices

📊 Automatic GST Calculations
Auto-computes:
CGST
SGST
IGST
Calculates missing percentage or tax amounts

📁 Multiple Input Modes
📷 Camera Capture
📂 PDF/Image Upload (Batch Processing)

💾 MongoDB Integration
Stores extracted invoice data
Stores user remarks separately
Tracks timestamps
Displays collection document count

🎤 Voice Feedback System
Record remarks using microphone
Speech-to-Text conversion
Append voice input to text remarks
Store feedback in database

🛠️ Tech Stack
Frontend/UI: Streamlit
AI Model: Google Gemini (gemini-2.5-flash)
Database: MongoDB
Speech Recognition: SpeechRecognition + sounddevice
Data Processing: Pandas
Image Handling: Pillow
Environment Management: dotenv

📂 Project Structure
project-folder/
│
├── app.py
├── .env
├── requirements.txt
├── .gitignore
└── README.md

🔐 Environment Variables
Create a .env file in the root directory:

GEMINI_API_KEY=your_gemini_api_key_here
MONGODB_URI=mongodb://localhost:27017/product_invoice_scanner

⚙️ Installation Guide
1️⃣ Clone the Repository
git clone https://github.com/your-username/product-invoice-scanner.git

2️⃣ Create Virtual Environment
python -m venv venv
venv\Scripts\activate   # Windows

3️⃣ Install Dependencies
pip install -r requirements.txt

4️⃣ Start MongoDB
Make sure MongoDB is running locally: mongod
Or use MongoDB Atlas connection string in .env.

5️⃣ Run the App
streamlit run app.py

📊 Extracted JSON Structure
The system returns structured data in this format:
{
  "seller": {},
  "buyer": {},
  "invoice": {},
  "items": [],
  "total_amount": ""
}

🧠 How AI Extraction Works
Invoice image/PDF sent to Gemini
Strict GSTIN validation (15-character format)
Structured JSON returned
JSON cleaned & parsed
GST auto-calculation applied
Data stored in MongoDB

🎤 Voice Feedback Workflow
User selects recording duration
Microphone records audio
Audio converted to text
Text appended to remarks
Remarks saved to separate MongoDB collection

📌 Database Collections
product_invoice → Extracted invoices
user_remarks → User feedback

✅ System Status Panel
The sidebar displays:
MongoDB connection status
Available collections
Document counts

🔒 Security Considerations
GSTIN validation prevents incorrect extraction
No automatic GST correction
API keys stored in .env
JSON parsing safety checks
Database connection validation

📸 UI Overview
Modern gradient UI
Professional invoice theme
Expandable result sections
Product items displayed in table format
Clean feedback system

🌟 Future Improvements
Admin dashboard
Export to Excel/CSV
Authentication system
Cloud deployment
Invoice search functionality
Analytics dashboard

🤝 Contributing
Pull requests are welcome.
For major changes, please open an issue first to discuss improvements.