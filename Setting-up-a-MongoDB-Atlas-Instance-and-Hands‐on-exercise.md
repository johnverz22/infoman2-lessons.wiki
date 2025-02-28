
![image](https://github.com/user-attachments/assets/15a120a4-ac9b-4d1c-b526-bccb6bb158d3)

---

# **Guide to Setting Up a MongoDB Instance Using Atlas**  

### **1. Create a [MongoDB Atlas](https://www.mongodb.com/atlas/database) Account**  
- Go to [MongoDB Atlas](https://www.mongodb.com/atlas/database) and sign up.  
> Tip: You can sign up using your Google account
- (Optional) Fill in the Welcome to Atlas Form, whatever value.
- On the Deploy your cluster page, choose **Free**. Leave the default Cluster name, provider and region.
- Click **Create Deployment**

### **2. Connect to Cluster0**  

- For new account, a pop-up dialog will appear. Choose Username and Password then click teh **Create Database User** button to create an account to access the MongoDB database instance.
- Click **Connection Method** button.
- Under the **Access your data through tools**, choose **MongoDB for VS Code**
- Follow the following instruction. Make sure to copy your **Connection string** for the following step

### **Step 3: Connect to MongoDB Atlas**  
![Screenshot 2025-02-28 114828](https://github.com/user-attachments/assets/04c2dc5f-d4bd-4a12-89ce-8713a283d2d6)

- Open the **MongoDB Explorer** in VS Code (MongoDB icon in the left panel).  
- Click **"Add Connection"** > **Connect with connection string** > **Paste your connection string**.  
- Press **"Enter"** to Confirm.  

### **Step 4: Open a New Playground**  
- In **VS Code**, open the **Command Palette** (`Ctrl + Shift + P`).  
- Search **"MongoDB: Open Playground"** and select it.  
- Alternative: Click **Create New Playground** in the MongoDB Explorer. Then empty sample codes.
> The scripting language is JavaScript.

### **Step 5: Switch to or Create new Database**  
```javascript
use("school");
```  

### **Step 6: Create a Collection**  
A **collection** groups document. It is the counterpart of `table` in RDBMS.
```javascript
db.createCollection("students");
```  

### **Step 7. Insert Documents**  
```javascript
db.students.insertMany([
  { name: "John Doe", age: 20, course: "Computer Science", year: "Junior" },
  { name: "Alice Smith", age: 22, course: "Information Technology", year: "Senior" },
  { name: "Bob Johnson", age: 19, course: "Software Engineering", year: "Sophomore" }
]);
```  

- Click the triangular button at the upper right window to run.
- Alternative: **Run** the command (`Ctrl + Shift + P` > **MongoDB: Run Selected Lines From Playground**).  

### **Step 8. Query Data**  
 **Find All Students**  
```javascript
db.students.find({});
```   
![image](https://github.com/user-attachments/assets/5e311926-7e0c-479d-8f3e-ff226ea366d9)
---
# **Allowing Access From Anywhere**
If you are having problem connecting to the MongoDB server, your IP address might not be added in the IP Access List Entry.
To allow connection from anywhere, click the **Network Access** from the sidebar then click **ALLOW ACCESS FROM ANYWHERE**.
![image](https://github.com/user-attachments/assets/c4168dfd-5566-4892-9873-93d83b48cef1)
