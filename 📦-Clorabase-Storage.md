Clorabase Storage provides a robust way to manage files within your project using your GitHub repository as a backend. It supports two primary modes: **Standard File Upload** (direct repository storage) and **Blob Upload** (utilizing GitHub Release assets for larger files).


## 🚀 Getting Started

Access the storage instance from your initialized `Clorabase` object.

### 🤖 Android (Clorabase4A)

```java
ClorabaseStorage storage = clorabase.getStorage();

```

### ☕ Java (Clorabase4J)


```java
ClorabaseStorage storage = clorabase.getStorage();

```


## 📂 Managing Directories

Organize your files using a traditional directory-like structure.

### 🤖 Android (Clorabase4A)

```
// Navigate to or create a "profile_pics" directory
ClorabaseStorage profiles = storage.directory("profile_pics");

```

### ☕ Java (Clorabase4J)

```java
// Navigate to or create a "documents" directory
ClorabaseStorage docs = storage.directory("documents");

```

## 📤 Uploading Files

Clorabase handles file uploads differently based on file size and requirements.

### 🤖 Android (Clorabase4A)

_Operations are asynchronous and results are handled via Tasks or Listeners_.

```java
InputStream stream = ...; // Your file stream

// 1. Standard Upload (Best for small files < 50MB)
storage.uploadFile(stream, "image.png", new ProgressListener() {
    @Override
    public void onProgress(long bytesRead, long totalBytes) {
        // Update UI progress bar
    }

    @Override
    public void onComplete() {
        // Upload finished!
    }

    @Override
    public void onError(Exception e) {
        // Handle error
    }
});

// 2. Blob Upload (Best for large files; uses GitHub Release assets)
storage.uploadBlob(stream, "video.mp4", listener);

```

### ☕ Java (Clorabase4J)

_Synchronous execution with progress tracking support_.


```java
InputStream stream = ...;

// Standard Upload
storage.uploadFile(stream, "data.zip", new ProgressListener() {
    @Override
    public void onProgress(long bytesRead, long totalBytes) {
        System.out.println("Progress: " + (bytesRead * 100 / totalBytes) + "%");
    }

    @Override
    public void onComplete(String resultSha) {
        System.out.println("Success! SHA: " + resultSha);
    }

    @Override
    public void onError(Exception e) {
        e.printStackTrace();
    }
});

```


## 📥 Retrieving Data

Download files or get input streams to read content.

### 🤖 Android (Clorabase4A)


```java
// Get raw bytes for small files
storage.getFile("config.txt").addOnSuccessListener(bytes -> {
    String content = new String(bytes);
});

// Get a stream for a blob (requires .ptr extension in name)
storage.getBlobStream("video.mp4.ptr").addOnSuccessListener(inputStream -> {
    // Read your stream here
});

```

### ☕ Java (Clorabase4J)

```java
// Synchronously get file bytes
byte[] content = storage.getFile("notes.txt");

// Get a direct download URL for a blob
URL url = storage.getBlobDownloadURL("media.mp4.ptr");

```


## 🛠️ File Management

List available files or delete those you no longer need.

### 🤖 Android (Clorabase4A)


```java
// List all files in the current directory
storage.listFiles().addOnSuccessListener(fileNames -> {
    for (String name : fileNames) {
        Log.d("Storage", "Found file: " + name);
    }
});

// Delete a standard file
storage.delete("old_log.txt");

// Delete a blob and its GitHub release asset
storage.deleteBlob("temp_video");

```

### ☕ Java (Clorabase4J)


```java
// List files synchronously
List<String> files = storage.listFiles();

// Delete file
storage.delete("image.jpg");

// Delete blob
storage.deleteBlob("backup_data");

```


## ⚠️ Important Notes

-   **Blob Storage**: Blob uploads consume two API calls—one to upload the asset to GitHub Releases and one to create a `.ptr` (pointer) file in your storage directory.
    
-   **File Limits**: Standard uploads are restricted to files under 50 MB. For anything larger, use the `uploadBlob` method.
    
-   **Permissions**: Ensure your GitHub token has `repo` and `workflow` scopes to allow management of repository content and release assets.