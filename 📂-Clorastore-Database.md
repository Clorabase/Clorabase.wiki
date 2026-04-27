Clorastore is a document-oriented NoSQL database that organizes data into **Collections** and **Documents**. All data is stored as encrypted JSON files in your GitHub repository, ensuring privacy and ease of access.

## 🚀 Initialization

To start using the database, you first need to get a reference to the **Root Collection**.

#### 🤖 Android (Clorabase4A)

```java
ClorastoreCollection db = clorabase.getDatabase();

```

#### ☕ Java (Clorabase4J)

```java
Collection db = clorabase.getDatabase();

```


## 🗺️ Navigating the Database

You can navigate through nested collections and documents using a path-like structure.

#### 🤖 Android (Clorabase4A)

```java
// Go into a sub-collection named "users"
ClorastoreCollection users = db.collection("users");

// Reference a specific document named "rahil"
ClorastoreDocument userDoc = users.document("rahil");

```

#### ☕ Java (Clorabase4J)

```java
// Go into a sub-collection
Collection users = db.collection("users");

// Reference a specific document
Document userDoc = users.document("rahil");

```

## 📝 CRUD Operations

Perform Create, Read, Update, and Delete operations on your documents.

#### 🤖 Android (Clorabase4A)

_Note: 4A operations return a `Task` and execute callbacks on the UI thread_.

```java
Map<String, Object> data = new HashMap<>();
data.put("name", "Rahil");
data.put("age", 20);

// SET: Overwrite document data
userDoc.setData(data).addOnSuccessListener(v -> {
    // Success!
});

// UPDATE: Update specific fields without overwriting
userDoc.put("city", "Chandigarh");

// GET: Retrieve document data
userDoc.getData().addOnSuccessListener(map -> {
    String name = (String) map.get("name");
});

// DELETE: Remove document
userDoc.delete();

```

#### ☕ Java (Clorabase4J)

_Note: 4J operations are synchronous and throw exceptions on failure_.

```java
Map<String, Object> data = new HashMap<>();
data.put("name", "Rahil");

// SET
userDoc.setData(data);

// UPDATE
userDoc.put("age", 20);

// GET
Map<String, Object> myData = userDoc.getData();

// DELETE
userDoc.delete();

```

## 🔍 Querying & Filtering

Filter your collection to find specific documents based on field values.

#### 🤖 Android (Clorabase4A)
```java
// Query users where age is greater than 18
db.collection("users").query()
    .whereGreater("age", 18)
    .addOnSuccessListener(documents -> {
        for (ClorastoreDocument doc : documents) {
            // Process each document
        }
    });

// Order results by a field
db.collection("users").query()
    .orderBy("timestamp", 10) // Limit to 10 results
    .addOnSuccessListener(docs -> { ... });

```

#### ☕ Java (Clorabase4J)


```java
// Synchronous query
List<Document> adults = db.collection("users").query()
    .whereGreater("age", 18);

// Order and limit
List<Document> latest = db.collection("users").query()
    .orderBy("timestamp", 5);

```


## 💡 Advanced Use Cases

-   **Encrypted Storage**: Every document is AES-encrypted using your token as a key before it hits GitHub.
    
-   **Automatic Timestamps**: The `setData` method automatically appends a `_timestamp` field to your records for easy sorting.
    
-   **Array Handling**: Use `addItem(field, value)` to manage list fields within a document asynchronously.