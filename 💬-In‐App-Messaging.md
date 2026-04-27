# 💬 In-App Messaging

The In-App Messaging module allows you to communicate with your users by displaying beautiful, targeted, and contextual messages. Messages are hosted as JSON files in your GitHub repository, meaning you can update or send new messages without releasing a new version of your app.


## 🚀 Quick Setup

The easiest way to get started is to let Clorabase handle everything automatically. This will fetch the latest valid message from your repository and display it to the user immediately.


```java
// Initialize and show the most recent message automatically
clorabase.initInAppMessaging(context);

```

## 🎨 Message Styles

Clorabase supports three distinct visual styles for your messages to match different use cases:

-   **Simple (Standard)**: A clean, centered dialog for general announcements. It is dismissible by clicking outside.
    
-   **Coupon (Success)**: Features a top banner image and is ideal for rewards or success notifications.
    
-   **Promo (A/B Testing)**: A high-impact promotional dialog with a colored header, product image, and a floating close button.
    


## 🛠️ Advanced Control

If you need more control, such as showing messages at specific times or handling button clicks yourself, you can use the messaging service directly.

### Manual Fetching & Display

```java
InAppMessaging messaging = clorabase.getMessagingService(context);

// Fetch messages without showing them immediately
messaging.fetch().addOnSuccessListener(queue -> {
    if (!queue.isEmpty()) {
        messaging.show(context);
    }
});

```

### Custom Click Listeners

You can override the default button behavior (which usually opens the message link) to perform custom app logic.


```java
messaging.setOnPrimaryClickListener((message, dialog) -> {
    // Perform custom action, like navigating to a specific screen
    dialog.dismiss();
});

```


## ⚙️ Backend Configuration

To send a message, create a `.json` file in your repository under the `{project}/messages/` directory. The service automatically filters out expired messages and handles "show once" logic using local preferences.

### JSON Structure


```json
{
  "title": "Welcome Reward! 🎁",
  "message": "Use code WELCOME20 to get 20% off on your first order.",
  "image": "https://example.com/banner.png",
  "link": "app://promo/details",
  "style": "COUPON",
  "show_once": true,
  "expiry": 1740000000000,
  "timestamp": 1710000000000
}

```

**Key Fields:**

-   `style`: Can be `SIMPLE`, `COUPON`, or `PROMO`.
    
-   `show_once`: If true, the message will never be shown again to the same user once dismissed.
    
-   `expiry`: A Unix timestamp (milliseconds). The message won't show after this time.
    
-   `image`: URL for the banner or illustration.
    
-   `link`: A deep link or web URL opened when the primary button is clicked.
    


## 💡 Best Practices

-   **Use Transparency**: Simple dialogs use a transparent window background for a modern look.
    
-   **Avoid Overlap**: The messaging system uses a priority queue based on the `timestamp` to ensure users see the newest information first.
    
-   **Lifecycle Awareness**: The library automatically checks if an Activity is finishing or destroyed before attempting to show a dialog to prevent crashes.