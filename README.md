# CST8917 Lab 2 – Azure Durable Functions Image Processing Pipeline
## Name: Rohan Surti
---
## Overview
This project implements a **serverless image processing pipeline** using **Azure Durable Functions**.  
When an image is uploaded to Blob Storage, a workflow is triggered that processes the image and stores the results in Table Storage.  
The processed results can then be retrieved using an HTTP endpoint.

---
### 🎥 Demo Video

Watch the demonstration video here:

👉 YouTube Demo Link https://youtu.be/4jVkd7mWzzU

---
## Features
- Blob-triggered function to detect image uploads
- Durable Orchestrator to manage workflow
- Parallel Activity Functions for processing
- Azure Table Storage integration
- HTTP endpoint to retrieve results
- Local development using Azurite
- Cloud deployment using Azure Functions

---

## Architecture
1. Image uploaded to **Blob Storage (`images` container)**
2. Blob Trigger activates the workflow
3. Durable Orchestrator coordinates activities:
   - Image analysis
   - Result storage
4. Results saved in **Table Storage**
5. HTTP endpoint allows retrieval of results

---

## Prerequisites
Make sure the following are installed:

- Python 3.10+
- Azure Functions Core Tools
- Azure CLI
- Visual Studio Code
- Azure Functions Extension (VS Code)
- Azurite (Storage Emulator)
- REST Client Extension (optional for `.http` testing)

---

##  How to Run Locally

### 1️⃣ Clone the Repository
```bash
git clone <repo_link>
cd CST8917_Lab2
```

### 2️⃣ Install Dependencies
```bash
pip install -r requirements.txt
```
### 3️⃣ Configure Local Settings

Copy the example file:
```bash
cp local.settings.example.json local.settings.json
```
Update values inside local.settings.json:
```bash
{
  "AzureWebJobsStorage": "UseDevelopmentStorage=true",
  "ImageStorageConnection": "UseDevelopmentStorage=true"
}
```
### 4️⃣ Start Azurite (Local Storage)

In VS Code:

Open Command Palette → Azurite: Start

OR via terminal:

azurite
### 5️⃣ Run the Function App
```bash
func start
```
You should see:
```bash
http://localhost:7071/api/results
```
### 6️⃣ Upload an Image

Open Azure Storage Explorer

Navigate to:
```bash
Local Emulator → Blob Containers → images
```
Upload any image file

### 7️⃣ Verify Execution

Check terminal logs for:
```bash
Blob trigger execution

Orchestrator start

Activity functions execution

Data stored in Table Storage
```
### 8️⃣ Test HTTP Endpoint
Get all results:
```bash
GET http://localhost:7071/api/results
```

Get specific result:
```bash
GET http://localhost:7071/api/results/{id}
```
You can also use:
```bash
test-function.http
```
Or using curl:
```bash
curl http://localhost:7071/api/results
```
☁️ Running in Azure

Deploy the Function App using VS Code or Azure CLI

Configure Application Settings with a valid Storage Connection String

Upload an image to the Azure Blob container

Access results using:
```bash
https://<your-function-app>.azurewebsites.net/api/results
```

## Conclusion

In this lab, a serverless image processing pipeline was successfully developed using Azure Durable Functions. The system demonstrates how an image upload can trigger an event-driven workflow, where multiple functions work together to process data and store results efficiently.

By integrating Blob Storage, Durable Functions, and Table Storage, this project highlights key cloud concepts such as orchestration, scalability, and loose coupling between components. The implementation also shows how HTTP endpoints can be used to retrieve processed results, making the system interactive and user-friendly.

Overall, this lab provided practical experience with building and testing a real-world, event-driven architecture both locally using Azurite and in the cloud using Azure services.
