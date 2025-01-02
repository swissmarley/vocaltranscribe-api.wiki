# Getting Started

## Installation
1. Clone the Repository:
git clone https://github.com/swissmarley/vocaltranscribe-api.git
cd vocaltranscribe-api
2. Install Dependencies:
pip install -r requirements.txt
3. Setup SSL Certificates: Ensure you have cert.pem and key.pem in your project root.

## Setup
1. Database Setup: Create the database by running:
python create_db.py
2. Run the Server:
flask run --cert=cert.pem --key=key.pem