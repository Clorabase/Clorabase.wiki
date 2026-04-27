# 🚀 Getting Started with Clorabase

Clorabase is a lightweight, serverless Backend-as-a-Service (BaaS) that turns your GitHub repository into a powerful backend for your Android applications. By leveraging GitHub's infrastructure, you can manage data, files, and updates at zero cost.

## 🛠️ Prerequisites

Before you dive in, ensure you have these essentials ready:

-   **GitHub Personal Access Token**: A token with `repo` and `workflow` scopes to authorize the SDK.
    
-   **A GitHub Account**: Where your data will live in a repository named `Clorabase-projects`.
    
-   **Android Environment**: Minimum SDK version supported by the library components (Android 5.0+ recommended).
    

## 🏁 Initialization

The first step is to initialize the `Clorabase` singleton instance. This connects your app to your GitHub repository and prepares the underlying services.


```java
try {
    // Replace with your actual credentials
    Clorabase clorabase = Clorabase.getInstance(
        "your_github_username", 
        "your_personal_access_token", 
        "your_project_name"
    );
} catch (Exception e) {
    // Handle initialization errors (e.g., blank parameters)
    e.printStackTrace();
}
```

## 🛰️ Accessing Modules

Once initialized, you can access all Clorabase services through the main instance. Each module is designed to be intuitive and developer-friendly.

**📂 Database (Clorastore)**

Get the root collection to start managing your NoSQL-style encrypted data.


```java
ClorastoreCollection db = clorabase.getDatabase();
```

**📦 Storage**

Access the storage bucket to upload images, documents, or large binary blobs.


```java
ClorabaseStorage storage = clorabase.getStorage();
```

**💬 In-App Messaging**

Trigger the messaging service to display remote announcements or promos instantly.


```java
clorabase.initInAppMessaging(context);
```

**🔄 In-App Updates**

Keep your users up-to-date by checking for new APK versions hosted on GitHub.

```java
clorabase.initInAppUpdate(context);
```

## 📱 The Console App

To make your life easier, use the **Clorabase Console** (companion Android app). It allows you to:

-   Visually browse and edit your database collections.
    
-   Manage file uploads and storage folders.
    
-   Compose and schedule In-App messages without writing JSON manually.
    
-   Configure update versions for your application.
    

### 💡 Pro Tip

Always initialize Clorabase in your `Application` class or the entry point of your app to ensure all services are ready before your UI components need them!