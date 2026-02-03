# 🎧 Customer Support Response Generator

A Python-based application that generates professional customer support responses using Azure OpenAI.  
This project was developed as part of an internship assignment with a focus on prompt engineering and reusable prompt templates.

---

## 🚀 Features

- Generates professional customer support replies using Azure OpenAI  
- Supports multiple support domains:
  - General Support
  - Technical Support
  - Billing Support  
- Prompt templates are stored as external text files  
- Easy to extend with new support domains  
- Environment-variable based configuration  
- Interactive console-based conversation

---

## 📂 Project Structure

customer-support-response-generator/
│
├── prompts/
│   ├── general_support.txt
│   ├── technical_support.txt
│   └── billing_support.txt
│
└── src/
    └── support_response_generator.py

---

## 🛠️ Setup

git clone https://github.com/Ishashetty07/customer-support-response-generator.git  
cd customer-support-response-generator  
pip install openai python-dotenv

---

## 🔐 Environment Variables

Create a .env file in the project root:

AZURE_OPENAI_API_KEY=your_api_key  
AZURE_OPENAI_ENDPOINT=https://your-resource-name.openai.azure.com/  
AZURE_OPENAI_DEPLOYMENT=your-deployment-name

---

## ▶️ Run

python src/support_response_generator.py

---

## 🧭 Usage

Select a support domain:

1. General Support  
2. Technical Support  
3. Billing Support  

Enter a customer message when prompted.  
Type exit to end the conversation.

---

## ✏️ Customization

You can change the product name in the code:

{"product_name": "Smart Fitness Watch"}

To add a new support domain:
1. Add a new prompt file inside the prompts folder
2. Register it in the menu inside the Python file

---

## 🌐 API Used

Azure OpenAI Service

---

## 👤 Author

Isha Shetty
