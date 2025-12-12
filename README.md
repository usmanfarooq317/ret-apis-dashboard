# 🔐 IBM/RSA RET-API Dashboard (Flask + Docker)

This project provides a single-file Flask application with an embedded HTML dashboard to:
✔ Encrypt login credentials using RSA  
✔ Authenticate using IBM CorporateLogin API  
✔ Automatically call other APIs after successful login  
✔ Display all responses in a clean dashboard  
✔ Fully containerized using Docker & docker-compose  

---  

## 🚀 Features

- Python + Flask backend (single file `app.py`)
- HTML/CSS/JS frontend embedded inside Python
- Uses RSA encryption (IBM public key)
- No timeout for API requests (as requested)
- Uses port `5020`
- Docker & docker-compose supported
- Jenkins Added
- Simple `requirements.txt` file

---  

## 📁 Project Structure

.
├── app.py
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
├── README.md
└── retailergateway.pem # IBM Public Key (must be placed manually)
