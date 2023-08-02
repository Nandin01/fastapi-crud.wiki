Welcome to the fastapi-crud wiki!

**To set up the FastAPI Todo app, follow these steps:**
1. Deploy MongoDB in Docker: First, make sure you have Docker installed. Then, run the MongoDB Docker image using the following command:
![image](https://github.com/Nandin01/fastapi-crud/assets/95683647/99ace04e-bac1-4c99-83a7-ffaf26f12009)

2. Created MongoDB Collection: After setting up MongoDB, create a collection named todo.todos where the Todo items will be stored.
![image](https://github.com/Nandin01/fastapi-crud/assets/95683647/2f409ce0-e02a-4278-8c7f-20d3c9636fa5)

3.Connecting to MongoDB Compass: You can use MongoDB Compass, a desktop application, to interact with the MongoDB database. Connect to the MongoDB instance running at localhost:27017 using MongoDB Compass.
![image](https://github.com/Nandin01/fastapi-crud/assets/95683647/074749ef-31c2-4ec1-8cad-173bfcfeed40)

**Now, you can start using the FastAPI Todo app**
Posting a Todo: Use the FastAPI app to create a new Todo item by sending a POST request with the title and description. You can do this using tools like curl or any API client. The Todo item will be added to the MongoDB database.
![image](https://github.com/Nandin01/fastapi-crud/assets/95683647/f15555c2-248e-482e-b603-a1b87cce5c8a)

Filtering by ObjectId: Each Todo item is assigned a unique ObjectId by MongoDB. You can use this ObjectId to filter and retrieve specific Todo items from the database.
Updating and Deleting Todo Items: To update a Todo item, send a PUT request with the updated title, description, or completion status. Similarly, to delete a Todo item, send a DELETE request with the ObjectId of the item you want to delete.  
![image](https://github.com/Nandin01/fastapi-crud/assets/95683647/795883e2-2214-4ec3-93d5-d7ff1d13726c)


**API Documentation:** For comprehensive API documentation, access the Swagger UI at http://localhost:8000/docs. This interactive interface provides details about all the API endpoints, request methods, parameters, and response formats.
![image](https://github.com/Nandin01/fastapi-crud/assets/95683647/07241905-2521-4e0a-9851-4ea8fb7753c9)

