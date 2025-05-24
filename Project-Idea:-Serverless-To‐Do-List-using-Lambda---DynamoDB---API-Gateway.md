
# ✅ Project Idea: Serverless To-Do List using Lambda + DynamoDB + API Gateway

Build a simple, scalable, and cost-effective **to-do list web app** using 100% serverless services. This is a perfect introduction to **event-driven architecture** with real database operations, REST APIs, and dynamic content — without managing a single server.

---

## 🧱 Tech Stack

- **Frontend**: HTML/CSS/JS or React (optional)
- **Backend**: AWS Lambda (serverless functions)
- **Database**: DynamoDB (NoSQL)
- **API**: Amazon API Gateway (RESTful endpoints)
- **Auth** (optional): AWS Cognito or API Keys

---

## 🛠️ Core Features

- Add new tasks
- List all tasks
- Mark tasks as completed
- Delete tasks

---

## 🧰 Step-by-Step Overview

### Step 1: Create a DynamoDB Table
- Table name: `ToDoItems`
- Primary key: `id` (String)
- Add secondary index for filtering (optional)

### Step 2: Write Lambda Functions
Create separate Lambda functions for:
- `createTask`: inserts a new item
- `getTasks`: lists all items
- `updateTask`: marks task as done
- `deleteTask`: deletes an item

Example (Python):

```python
import boto3
import uuid

def lambda_handler(event, context):
    dynamo = boto3.resource('dynamodb')
    table = dynamo.Table('ToDoItems')

    task = {
        'id': str(uuid.uuid4()),
        'title': event['title'],
        'done': False
    }

    table.put_item(Item=task)
    return {'statusCode': 200, 'body': 'Task created'}
```

### Step 3: Set Up API Gateway
- Create a new REST API
- Add routes: `POST /tasks`, `GET /tasks`, `PUT /tasks/{id}`, `DELETE /tasks/{id}`
- Link each route to its corresponding Lambda function
- Enable CORS for frontend integration

### Step 4: Connect a Frontend
- Use simple HTML/JS or React to call your API Gateway endpoints
- Use `fetch` or `axios` for HTTP requests
- Deploy frontend on S3 if desired

---

## 🧠 Why This Project?

- Learn how Lambda, API Gateway, and DynamoDB work together
- Practice building real CRUD apps on AWS
- Great foundation for building larger applications
- Teaches IAM permissions, API design, and scalable infrastructure

---

## 🔐 Optional Enhancements

- Add user authentication via AWS Cognito
- Store timestamps and sort by `createdAt`
- Deploy via CloudFormation or SAM for CI/CD

---

## 🔗 Helpful Links

- [DynamoDB Docs](https://docs.aws.amazon.com/dynamodb/)
- [AWS Lambda Docs](https://docs.aws.amazon.com/lambda/)
- [API Gateway Docs](https://docs.aws.amazon.com/apigateway/)
- [CORS Configuration](https://docs.aws.amazon.com/apigateway/latest/developerguide/how-to-cors.html)

---

## 📚 Sources

- [AWS Serverless Application Model (SAM)](https://docs.aws.amazon.com/serverless-application-model/)
- [Full Serverless Tutorial](https://aws.amazon.com/getting-started/hands-on/run-serverless-code/)