To get the most out of Clorabase while staying well within the GitHub API rate limits, it is essential to understand how the SDK interacts with GitHub's infrastructure. While GitHub provides a generous **5,000 requests per hour** for authenticated users, efficient data management will ensure your app remains snappy and scalable.

### 📉 Understanding API Consumption

In Clorabase, not all operations are created equal:

-   **Write Operations (High Cost)**: Methods like `setData()`, `put()`, `update()`, `delete()`, and `uploadFile()` interact directly with the GitHub REST API and consume your rate limit.
    
-   **Read Operations (Low/No Cost)**: Methods like `fetch()` or `getRaw()` utilize GitHub's public raw content delivery network (CDN) which generally does not count against your primary API rate limit.
    

----------

### 🚀 Data Management Strategies

#### 1. Batch Your Updates

Instead of calling `put()` multiple times for different fields, which triggers a separate API call for each field, use the `update()` method to send multiple changes in a single request.

-   **Avoid**: Calling `doc.put("name", "X")` followed by `doc.put("age", 25)`.
    
-   **Better**: Use `doc.update(mapOfFields)` to commit all changes at once.
    
>[!NOTE]
> Some write functions calls the API twice.

#### 2. Respect the Update Cooldown

The SDK enforces a **5-second cooldown** between updates to the same document. This is designed to prevent "spamming" the GitHub commit history and exhausting your limits. If you need to update data frequently, consider caching the changes locally and committing them to Clorabase only when the user leaves the screen or at set intervals.

#### 3. Optimize Document Size

While Clorabase supports documents up to **2 MB**, smaller documents are faster to encrypt, upload, and fetch.

-   Break large data structures into multiple smaller documents within a collection.
    
-   Use the `addItem()` method sparingly for very long lists, as the entire document must be re-encrypted and re-uploaded every time a list changes.
    

----------

### 📦 Storage Optimization

#### 1. Use Blobs for Large Files

For files larger than **25 MB** (or certainly for those nearing the **50 MB** REST limit), always use `uploadBlob()`.

-   **Standard Uploads**: These use the REST API and convert your file to a Base64 string, which increases the data size by ~33% and consumes API quota.
    
-   **Blob Uploads**: These use GitHub Release Assets, which are designed for binary data and are much more efficient for the GitHub infrastructure.
    

#### 2. Check for File Existence

Before uploading, use the SDK's internal logic (or your own metadata) to check if a file already exists. Re-uploading the same content unnecessarily wastes API calls.

----------

### 🛡️ Security and Performance

#### 1. Keep Your Token Secure

Never hardcode your GitHub Personal Access Token directly in your code if you plan to share your project. Use environment variables or secure storage to keep your 5,000-request quota safe from unauthorized use.

#### 2. Monitor Your Quota

You can check your remaining API limit programmatically to implement "graceful degradation" (e.g., disabling write features when the limit is low).

#### 3. Use Main Thread Handlers

In Android, the SDK automatically handles thread switching, returning results to the main UI thread. Avoid wrapping Clorabase calls in your own `new Thread()` blocks unless necessary, as the SDK already manages an internal thread pool for background tasks.