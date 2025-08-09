WhatsApp-Driven Google Drive Assistant (n8n Workflow)
This project is an n8n workflow that creates a low-code assistant for Google Drive, accessible via WhatsApp.
It allows you to manage files and folders using simple text commands, while automatically logging all actions to a Google Sheets spreadsheet for a complete audit trail.

📂 Project Deliverables
This repository contains everything needed to replicate and run the project:

workflow.json – The core n8n workflow file (import directly into your n8n instance).

env-sample – Template for configuring your n8n Docker environment variables.

README.md – Setup and usage guide (this document).

Demo Video – A short (<5 min) video showing the workflow in action via WhatsApp.

⚙️ Setup & Deployment
1. Self-Host n8n via Docker (Recommended)
Install Docker and Docker Compose.

Create a docker-compose.yml file and set environment variables (refer to env-sample).

Run:

bash
Copy
Edit
docker-compose up -d
This starts your n8n container.

2. Obtain & Configure Credentials
You will need API credentials for three services:

🔹 Twilio Sandbox for WhatsApp
Get your Account SID and Auth Token from the Twilio Console.

Obtain your Twilio Sandbox WhatsApp URL.

This will link to your n8n webhook.

🔹 Google Drive & Google Sheets
Create an OAuth 2.0 Client ID (type: Web application) in Google Cloud Console.

Add your n8n OAuth Callback URL to Authorized Redirect URIs.

🔹 OpenAI GPT-4o
Get your API key from OpenAI.

3. Import & Activate the Workflow
In n8n, go to Workflows → Import from file → Select workflow.json.

Open the Webhook node in the workflow and copy the Test URL.

In Twilio WhatsApp Sandbox settings, paste this URL in the "When a message comes in" field.

Toggle the workflow from Inactive to Active.

💬 Command Syntax
Use these exact commands via WhatsApp:

Command	Description
LIST /your_folder_name	Lists all files/folders inside the specified folder.
DELETE /your_folder_name/your_file.txt CONFIRM	Deletes the specified file after confirmation.
MOVE /source_folder_name/your_file.txt /destination_folder_name	Moves the file between folders.
SUMMARY /your_folder_name/your_file.pdf	Generates a summary of the file (using OpenAI).

🌟 Optional Extensions
Natural Language Commands – Add an LLM node to process plain English instructions. Example:
"Delete the report.pdf file" instead of strict commands.

Webhook Security – Use a secured endpoint for production deployment.

📹 Demo
A short demo video is included in this repository showing:

Sending WhatsApp commands

Performing Google Drive actions

Logging results in Google Sheets