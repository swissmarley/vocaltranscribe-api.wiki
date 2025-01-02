# User Guide

## Registering a New Account
To create a new user account with a subscription plan:

python create_account.py user@example.com --plan silver

## Generating API Keys
Generate an API key by making a POST request with your JWT token:

curl -X POST https://localhost:5003/generate-api-key \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"

## Transcribing Audio Files
To transcribe an audio file, make a POST request with your API key, the audio file, and the language:

Using cURL:

curl -X POST -H "X-API-Key: your_api_key" \
     -F "audio=@speech.mp3" \
     -F "language=spanish" \
     https://your-api-url/speech-to-text
Using Python:

import requests

url = 'https://your-api-url/speech-to-text'
files = {'audio': open('speech.mp3', 'rb')}
data = {'language': 'spanish'}
headers = {'X-API-Key': 'your_api_key'}

response = requests.post(url, files=files, data=data, headers=headers)
print(response.text)
Using Axios (JavaScript):

const axios = require('axios');
const FormData = require('form-data');
const fs = require('fs');

const form = new FormData();
form.append('audio', fs.createReadStream('speech.mp3'));
form.append('language', 'spanish');

axios.post('https://your-api-url/speech-to-text', form, {
  headers: {
    'X-API-Key': 'your_api_key',
    ...form.getHeaders()
  }
})
.then(response => {
  console.log(response.data);
})
.catch(error => {
  console.error(error);
});
Using PHP:

<?php
$apiKey = 'your_api_key';
$audioFilePath = 'speech.mp3';
$language = 'spanish';

$ch = curl_init();
curl_setopt($ch, CURLOPT_URL, 'https://your-api-url/speech-to-text');
curl_setopt($ch, CURLOPT_RETURNTRANSFER, 1);
curl_setopt($ch, CURLOPT_POST, 1);

$data = [
    'audio' => new CURLFile($audioFilePath),
    'language' => $language
];
$headers = [
    'X-API-Key: ' . $apiKey
];
curl_setopt($ch, CURLOPT_HTTPHEADER, $headers);
curl_setopt($ch, CURLOPT_POSTFIELDS, $data);

$response = curl_exec($ch);
curl_close($ch);

echo $response;
?>