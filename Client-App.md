## Usage

Follow the steps below to set up and run the client application for testing Vocaltranscribe API Server.

1. Navigate to the Client Directory

Open your terminal or command prompt and change your current directory to the client-app folder:
```bash
cd client-app
```

2. Install Required Dependencies

Ensure you have Python installed on your system. Then, install the necessary packages using pip:
```bash
pip install -r requirements.txt
```

3. Run the Application
```bash
python main.py
```

4. Configure the Application

Once the application is running, follow these steps within the app interface:
1.	Insert API URL: Enter the URL of your Speech to Text API server in the designated field.
	
2.	Enter API Key: Provide your API Key to authenticate requests to the server.

3.	Select Audio File: Click on the file selector to choose the audio file you want to transcribe.

4.	Choose Language: Select the language of the audio file from the available options.


5. Transcribe the Audio

After configuring the necessary details:
1.	Click the Transcribe button.

2.	Wait for the transcription process to complete.

3.	View the transcribed text displayed within the application.