# API Documentation

## Endpoint Overview
- POST /register: Register a new user account.
- POST /generate-api-key: Generate an API key.
- POST /speech-to-text: Transcribe an audio file.

## Detailed Endpoint Descriptions
Register a New User

Endpoint: /register

Method: POST

Parameters:

email (string): User's email address.
plan (string): Subscription plan (free, silver, gold).
Response:

200 OK: User registered successfully.
400 Bad Request: Invalid input or user already exists.
Generate API Key

Endpoint: /generate-api-key

Method: POST

Headers:

Authorization: Bearer YOUR_JWT_TOKEN
Response:

200 OK: API key generated successfully.
401 Unauthorized: Invalid or expired JWT token.
Transcribe Audio

Endpoint: /speech-to-text

Method: POST

Headers:

X-API-Key: your_api_key
Parameters (multipart/form-data):

audio (file): Audio file to transcribe.
language (string): Language of the audio.
Response:

200 OK: Transcription result.
400 Bad Request: Invalid input.
401 Unauthorized: Invalid API key.

## Example Requests and Responses
Please refer to the [User Guide](#transcribing-audio-files) section for example requests and responses in various programming languages.