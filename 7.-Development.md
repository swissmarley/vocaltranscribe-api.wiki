# Development

## Setting Up a Development Environment
Clone the Repository:
git clone https://github.com/swissmarley/vocaltranscribe-api.git
cd vocaltranscribe
Install Dependencies:
pip install -r requirements.txt
Setup SSL Certificates: Ensure you have cert.pem and key.pem in your project root.
Database Setup: Create the database by running:
python create_db.py
Run the Server:
flask run --cert=cert.pem --key=key.pem

## Running Tests
To run tests, use the following command:

pytest

## Contribution Guidelines
We welcome contributions! Please read our Contributing Guidelines for more details.