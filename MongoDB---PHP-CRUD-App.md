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
mongo
```
or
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
  extension=php_mongodb.dll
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

<head></head><h1 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">🛠 PHP MongoDB CRUD - Code Files</h1><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">1.<span class="Apple-converted-space"> </span><code>config.php</code></h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>MongoDB Connection Setup</strong></p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-php">&lt;?php
// config.php
require 'vendor/autoload.php'; // Load Composer libraries

try {
    // Create a MongoDB client instance
    $client = new MongoDB\Client("mongodb://localhost:27017");

    // Select database and collection
    $db = $client-&gt;selectDatabase('testdb');
    $collection = $db-&gt;selectCollection('users');
} catch (Exception $e) {
    http_response_code(500);
    echo json_encode(['error' =&gt; 'Could not connect to MongoDB', 'details' =&gt; $e-&gt;getMessage()]);
    exit;
}
?&gt;
</code></pre><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">2.<span class="Apple-converted-space"> </span><code>create.php</code></h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Insert a New Document</strong></p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-php">&lt;?php
// create.php
header('Content-Type: application/json');
require 'config.php';

// Read POSTed data (JSON)
$data = json_decode(file_get_contents('php://input'), true);

if (!$data || empty($data['name']) || empty($data['email'])) {
    http_response_code(400);
    echo json_encode(['error' =&gt; 'Name and Email are required']);
    exit;
}

try {
    $insertResult = $collection-&gt;insertOne([
        'name' =&gt; $data['name'],
        'email' =&gt; $data['email'],
        'created_at' =&gt; new MongoDB\BSON\UTCDateTime()
    ]);

    echo json_encode([
        'message' =&gt; 'User created successfully',
        'id' =&gt; (string) $insertResult-&gt;getInsertedId()
    ]);
} catch (Exception $e) {
    http_response_code(500);
    echo json_encode(['error' =&gt; 'Failed to create user', 'details' =&gt; $e-&gt;getMessage()]);
}
?&gt;
</code></pre><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">3.<span class="Apple-converted-space"> </span><code>read.php</code></h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Retrieve All Documents</strong></p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-php">&lt;?php
// read.php
header('Content-Type: application/json');
require 'config.php';

try {
    $users = $collection-&gt;find()-&gt;toArray();

    // Convert MongoDB\BSON\ObjectId to string
    $response = array_map(function($user) {
        $user['_id'] = (string) $user['_id'];
        if (isset($user['created_at'])) {
            $user['created_at'] = $user['created_at']-&gt;toDateTime()-&gt;format('Y-m-d H:i:s');
        }
        return $user;
    }, $users);

    echo json_encode($response);
} catch (Exception $e) {
    http_response_code(500);
    echo json_encode(['error' =&gt; 'Failed to fetch users', 'details' =&gt; $e-&gt;getMessage()]);
}
?&gt;
</code></pre><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">4.<span class="Apple-converted-space"> </span><code>update.php</code></h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Update a Document</strong></p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-php">&lt;?php
// update.php
header('Content-Type: application/json');
require 'config.php';

$data = json_decode(file_get_contents('php://input'), true);

if (!$data || empty($data['id'])) {
    http_response_code(400);
    echo json_encode(['error' =&gt; 'ID is required']);
    exit;
}

try {
    $updateFields = [];

    if (!empty($data['name'])) {
        $updateFields['name'] = $data['name'];
    }
    if (!empty($data['email'])) {
        $updateFields['email'] = $data['email'];
    }

    if (empty($updateFields)) {
        http_response_code(400);
        echo json_encode(['error' =&gt; 'Nothing to update']);
        exit;
    }

    $updateResult = $collection-&gt;updateOne(
        ['_id' =&gt; new MongoDB\BSON\ObjectId($data['id'])],
        ['$set' =&gt; $updateFields]
    );

    echo json_encode([
        'message' =&gt; 'User updated',
        'modifiedCount' =&gt; $updateResult-&gt;getModifiedCount()
    ]);
} catch (Exception $e) {
    http_response_code(500);
    echo json_encode(['error' =&gt; 'Failed to update user', 'details' =&gt; $e-&gt;getMessage()]);
}
?&gt;
</code></pre><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">5.<span class="Apple-converted-space"> </span><code>delete.php</code></h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Delete a Document</strong></p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-php">&lt;?php
// delete.php
header('Content-Type: application/json');
require 'config.php';

$data = json_decode(file_get_contents('php://input'), true);

if (!$data || empty($data['id'])) {
    http_response_code(400);
    echo json_encode(['error' =&gt; 'ID is required']);
    exit;
}

try {
    $deleteResult = $collection-&gt;deleteOne([
        '_id' =&gt; new MongoDB\BSON\ObjectId($data['id'])
    ]);

    echo json_encode([
        'message' =&gt; 'User deleted',
        'deletedCount' =&gt; $deleteResult-&gt;getDeletedCount()
    ]);
} catch (Exception $e) {
    http_response_code(500);
    echo json_encode(['error' =&gt; 'Failed to delete user', 'details' =&gt; $e-&gt;getMessage()]);
}
?&gt;
</code></pre><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h1 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">⚡ How to Use the API</h1><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">You can use<span class="Apple-converted-space"> </span><strong>Postman</strong>,<span class="Apple-converted-space"> </span><strong>cURL</strong>, or any API testing tool to interact:</p>
Action | Endpoint | Method | Body (JSON) Example
-- | -- | -- | --
Create User | create.php | POST | { "name": "John", "email": "john@example.com" }
Read Users | read.php | GET | No body needed
Update User | update.php | POST | { "id": "YOUR_OBJECT_ID", "name": "Johnny" }
Delete User | delete.php | POST | { "id": "YOUR_OBJECT_ID" }

<hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h1 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">📦 Summary of Requirements</h1><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Before running:</p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p>MongoDB Server must be running locally.</p></li><li><p>PHP extension for MongoDB must be enabled.</p></li><li><p>Composer dependencies must be installed (<code>composer install</code>).</p></li></ul>