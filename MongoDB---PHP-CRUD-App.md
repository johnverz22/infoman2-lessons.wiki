# 📖 Setting up PHP, Composer, MongoDB Driver on Windows

## 1. Install PHP (for Windows)

> **Skip this if PHP is already installed.**

✅ **Download PHP** (Thread-safe version recommended):
- Go to [https://windows.php.net/download/](https://windows.php.net/download/)
- Choose the latest **Non-thread-safe x64** version under **VS16 x64** if you have PHP 8.x installed.
- If unsure, choose the latest stable PHP 8.x **Thread Safe** version.

✅ **Extract PHP**:
- Extract the ZIP to: `C:\php`

✅ **Add PHP to System PATH**:
- Open **Start Menu** → **Edit the system environment variables** → **Environment Variables** → **System variables** → **Path** → **Edit** → **New** → Add:
  ```
  C:\php
  ```

✅ **Verify PHP**:
Open **Command Prompt** and type:
```bash
php -v
```
You should see the PHP version.

---

## 2. Install Composer (PHP Dependency Manager)

✅ **Download Composer Installer**:
- Go to [https://getcomposer.org/Composer-Setup.exe](https://getcomposer.org/Composer-Setup.exe)

✅ **Install Composer**:
- During installation, it will ask for the PHP executable path. Point it to:
  ```
  C:\php\php.exe
  ```

✅ **Verify Composer**:
Open **Command Prompt** and type:
```bash
composer -V
```
You should see the Composer version.

---

## 3. Install MongoDB Server

✅ **Download MongoDB Community Server**:
- Visit [https://www.mongodb.com/try/download/community](https://www.mongodb.com/try/download/community)
- Choose:
  - Version: Latest Stable
  - OS: Windows
  - Package: MSI

✅ **Install** MongoDB using **default options** (install as a service).

✅ **Verify MongoDB**:
After install, check if running:
```bash
mongosh
```
(depends on your MongoDB version).

---

## 4. Install MongoDB Driver for PHP

✅ **Find your installed PHP version and architecture**:
```bash
php -i | findstr "PHP Version"
php -i | findstr "Architecture"
```
Example output:
- PHP Version => 8.2.6
- Architecture => x64

✅ **Download MongoDB PHP Extension**:
- Go to [https://pecl.php.net/package/mongodb](https://pecl.php.net/package/mongodb)
- Select the **DLL** version matching your PHP version and architecture.
  Example: For PHP 8.2 and x64 architecture, download `php_mongodb-1.15.0-8.2-ts-vs16-x64.zip`

✅ **Install the DLL**:
- Extract the ZIP file.
- Copy `php_mongodb.dll` into:
  ```
  C:\php\ext\
  ```

✅ **Enable MongoDB Extension in php.ini**:
- Open `C:\php\php.ini`
- Add the line:
  ```ini
  extension=mongodb
  ```

✅ **Verify MongoDB Extension**:
Restart Command Prompt, then check:
```bash
php -m | findstr mongodb
```
You should see `mongodb` listed.

---

## 5. Install MongoDB PHP Library via Composer

✅ In your project folder, run:
```bash
composer require mongodb/mongodb
```
This installs the official MongoDB PHP library.

---

# ✅ At This Point, Your System is Ready!

---

# 🚀 Starting the CRUD API Project (PHP + MongoDB + JSON Responses)

**Directory Structure Example:**
```
/php-mongo-crud
  ├── vendor/       (Composer dependencies)
  ├── config.php    (Database connection file)
  ├── create.php    (Create document)
  ├── read.php      (Read documents)
  ├── update.php    (Update document)
  ├── delete.php    (Delete document)
  ├── composer.json
```

---

# 🛠 PHP MongoDB CRUD - Code Files

---

## 1. `config.php`

**MongoDB Connection Setup**

```php
<?php
// config.php
require 'vendor/autoload.php'; // Load Composer libraries

try {
    // Create a MongoDB client instance
    $client = new MongoDB\Client("mongodb://localhost:27017");

    // Select database and collection
    $db = $client->selectDatabase('testdb');
    $collection = $db->selectCollection('users');
} catch (Exception $e) {
    http_response_code(500);
    echo json_encode(['error' => 'Could not connect to MongoDB', 'details' => $e->getMessage()]);
    exit;
}
?>
````


---

## 2. `create.php`

**Insert a New Document**

```php
<?php
// create.php
header('Content-Type: application/json');
require 'config.php';

// Read POSTed data (JSON)
$data = json_decode(file_get_contents('php://input'), true);

if (!$data || empty($data['name']) || empty($data['email'])) {
    http_response_code(400);
    echo json_encode(['error' => 'Name and Email are required']);
    exit;
}

try {
    $insertResult = $collection->insertOne([
        'name' => $data['name'],
        'email' => $data['email'],
        'created_at' => new MongoDB\BSON\UTCDateTime()
    ]);

    echo json_encode([
        'message' => 'User created successfully',
        'id' => (string) $insertResult->getInsertedId()
    ]);
} catch (Exception $e) {
    http_response_code(500);
    echo json_encode(['error' => 'Failed to create user', 'details' => $e->getMessage()]);
}
?>
```

---

## 3. `read.php`

**Retrieve All Documents**

```php
<?php
// read.php
header('Content-Type: application/json');
require 'config.php';

try {
    $users = $collection->find()->toArray();

    // Convert MongoDB\BSON\ObjectId to string
    $response = array_map(function($user) {
        $user['_id'] = (string) $user['_id'];
        if (isset($user['created_at'])) {
            $user['created_at'] = $user['created_at']->toDateTime()->format('Y-m-d H:i:s');
        }
        return $user;
    }, $users);

    echo json_encode($response);
} catch (Exception $e) {
    http_response_code(500);
    echo json_encode(['error' => 'Failed to fetch users', 'details' => $e->getMessage()]);
}
?>
```

---


## 4. `update.php`

**Update an Existing Document**

```php
<?php
// update.php
header('Content-Type: application/json');
require 'config.php';

// Read PUTed data
$data = json_decode(file_get_contents('php://input'), true);

if (!$data || empty($data['id']) || empty($data['name']) || empty($data['email'])) {
    http_response_code(400);
    echo json_encode(['error' => 'ID, Name, and Email are required']);
    exit;
}

try {
    $updateResult = $collection->updateOne(
        ['_id' => new MongoDB\BSON\ObjectId($data['id'])],
        ['$set' => ['name' => $data['name'], 'email' => $data['email']]]
    );

    echo json_encode(['message' => 'User updated successfully']);
} catch (Exception $e) {
    http_response_code(500);
    echo json_encode(['error' => 'Failed to update user', 'details' => $e->getMessage()]);
}
?>
````

---

## 5. `delete.php`

**Delete a Document**

```php
<?php
// delete.php
header('Content-Type: application/json');
require 'config.php';

// Read DELETE data
$data = json_decode(file_get_contents('php://input'), true);

if (!$data || empty($data['id'])) {
    http_response_code(400);
    echo json_encode(['error' => 'ID is required']);
    exit;
}

try {
    $deleteResult = $collection->deleteOne([
        '_id' => new MongoDB\BSON\ObjectId($data['id'])
    ]);

    echo json_encode(['message' => 'User deleted successfully']);
} catch (Exception $e) {
    http_response_code(500);
    echo json_encode(['error' => 'Failed to delete user', 'details' => $e->getMessage()]);
}
?>
```

---

# Testing with Postman

---
## 1. Enable testing local API. If you see the following error, click `Download Desktop Agent` to download postman agent and install on Windows.
![image](https://github.com/user-attachments/assets/668bc5b1-c4ea-4227-acb5-433adceab596)
## 2. Click `New Request` to go directly to testing the API endpoints.
## 3. Testing `create.php` endpoint.
![image](https://github.com/user-attachments/assets/1d062c8b-0fa4-4afa-8a96-5dff78a8bd1e)
## 4. Testing `read.php` endpoint.
![image](https://github.com/user-attachments/assets/11ab4aef-35a7-4a38-b7a1-4e2c913f7568)
## 5. Testing `update.php` endpoint. The `id` value is the previous document's id created after the `create.php`.
![image](https://github.com/user-attachments/assets/86d4bd8d-59d0-48d6-a025-3bcfaaa79ed7)
## 6. Testing `delete.php`. The `id` value is the previous document's id created after the `create.php`.
![image](https://github.com/user-attachments/assets/c1dc8e75-7505-43df-b074-eed024b485c2)
