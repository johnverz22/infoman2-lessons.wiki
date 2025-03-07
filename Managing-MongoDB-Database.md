## 1. Installing MongoDB

1. Download MongoDB from [MongoDB Official Site](https://www.mongodb.com/try/download/community).
2. Install MongoDB by following the instructions for your OS.
3. Start MongoDB service:
   - Windows: `mongod`
   - macOS/Linux: `sudo systemctl start mongod`

## 2. Connecting to MongoDB via Mongosh

1. Download [MongoSH](https://www.mongodb.com/try/download/shell)
2. Extract zipped file and open the folder. Open CMD at bin folder
3. In the command prompt window, type `mongosh` then press [ENTER] to login to the MongoDB server. 

## 3. Creating a Database

1. Use the `use` command to create a database:
   ```bash
   use myDatabase
   ```
   If the database does not exist, MongoDB creates it when you insert a document.

## 4. Showing Databases

1. List all available databases:
   ```bash
   show dbs
   ```
   If a database is empty, it will not appear in the list.

## 5. Creating a Collection

1. MongoDB creates a collection when you insert data:
   ```bash
   db.createCollection("users")
   ```

2. Verify collections:
   ```bash
   show collections
   ```

## 6. Deleting a Collection

1. Remove a collection:
   ```bash
   db.users.drop()
   ```
2. Confirm deletion by running:
   ```bash
   show collections
   ```

## 7. CRUD Operations

### Insert Documents

1. Insert a single document:
   ```bash
   db.users.insertOne({ name: "John Doe", age: 30, email: "john@example.com" })
   ```
2. Insert multiple documents:
   ```bash
   db.users.insertMany([
      { name: "Alice", age: 25, email: "alice@example.com" },
      { name: "Bob", age: 28, email: "bob@example.com" }
   ])
   ```

### Read Documents

1. Retrieve all documents:
   ```bash
   db.users.find()
   ```
2. Retrieve documents with a condition:
   ```bash
   db.users.find({ age: 25 })
   ```

### Update Documents

1. Update a single document:
   ```bash
   db.users.updateOne({ name: "John Doe" }, { $set: { age: 31 } })
   ```
2. Update multiple documents:
   ```bash
   db.users.updateMany({ age: { $lt: 30 } }, { $set: { status: "young" } })
   ```

### Delete Documents

1. Delete a single document:
   ```bash
   db.users.deleteOne({ name: "Alice" })
   ```
2. Delete multiple documents:
   ```bash
   db.users.deleteMany({ age: { $gt: 29 } })
   ```

## 8. Dropping a Database

1. Switch to the database:
   ```bash
   use myDatabase
   ```
2. Drop the database:
   ```bash
   db.dropDatabase()
   ```
3. Verify by listing databases:
   ```bash
   show dbs
   ```

## 9. Exiting MongoDB Shell

1. Type:
   ```bash
   exit
   ```
