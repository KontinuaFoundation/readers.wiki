
# iOS Logger Documentation

The ReaderIOS app includes a comprehensive logging system that captures application events, errors, and debug information. This system is particularly useful for debugging issues and collecting user feedback.

---

## Overview

The logging system consists of several components:

- **ApplicationLogger**: Core logging implementation  
- **Logger**: Static interface for easy logging throughout the app  
- **LogLevel**: Defines log severity levels  
- **LogEntry**: Structure for individual log entries  
- **LoggerCategories**: Pre-defined categories for different app areas  

---

## Basic Usage

### Simple Logging

Use the static `Logger` interface for basic logging:

```swift
// Info level logging
Logger.info("User logged in successfully")

// Warning
Logger.warning("Network connection is slow")

// Error
Logger.error("Failed to load PDF")

// Debug
Logger.debug("View controller loaded")

// Critical
Logger.critical("Database corruption detected")
```

### Logging with Categories

Specify categories to organize logs by feature area:

```swift
Logger.info("PDF loaded successfully", category: "PDF")
Logger.error("Network timeout", category: "Network")
Logger.debug("Button tapped", category: "UserAction")
```

### Using Pre-defined Categories

The system includes pre-defined categories for common logging scenarios:

```swift
// Network logging
Logger.Network.request("https://api.example.com/data", method: "GET")
Logger.Network.response("https://api.example.com/data", statusCode: 200)
Logger.Network.error(networkError, url: "https://api.example.com/data")

// PDF operations
Logger.PDF.documentLoaded(workbookId)
Logger.PDF.pageChanged(to: 5, workbook: workbookId)
Logger.PDF.annotationSaved()

// User actions
Logger.UserAction.buttonTapped("Submit Feedback")
Logger.UserAction.viewAppeared("PDFViewController")
Logger.UserAction.featureUsed("Highlight Text")

// App lifecycle
Logger.AppLifecycle.launched()
Logger.AppLifecycle.willEnterForeground()
Logger.AppLifecycle.didEnterBackground()
Logger.AppLifecycle.memoryWarning()
```

---

## Log Levels

The system supports five log levels, from least to most severe:

- **Debug (🐛)**: Detailed information for debugging  
- **Info (ℹ️)**: General informational messages  
- **Warning (⚠️)**: Warning conditions that might need attention  
- **Error (❌)**: Error conditions that prevented normal operation  
- **Critical (🚨)**: Critical failures requiring immediate attention  

---

## Log Storage

- Logs are stored in a circular buffer with a default size of 500 entries  
- When the buffer is full, oldest logs are removed automatically  
- Logs are stored in memory only and are not persisted to disk  

---

## Retrieving Logs

### Get Recent Logs

```swift
// Get the last 50 logs (default)
let recentLogs = Logger.getRecentLogs()

// Get the last 100 logs
let moreLogs = Logger.getRecentLogs(count: 100)
```

### Get Logs for Feedback

When a user submits feedback, the system automatically includes the last 100 logs:

```swift
// Get formatted logs for email feedback
let logText = Logger.getLogsForFeedback()

// Get logs as JSON for structured feedback
let logsJSON = Logger.getLogsForFeedbackJSON()
```

The JSON format includes:

- Device information (model, OS version, app version)  
- Summary statistics (total logs, error count, warning count)  
- Individual log entries with timestamps and metadata  

### Clear Logs

```swift
// Clear all logs from the buffer
Logger.clearLogs()
```

---

## Best Practices

### 1. Use Appropriate Log Levels

- **Debug**: Use for detailed debugging information not needed in production  
- **Info**: Use for general app flow and successful operations  
- **Warning**: Use for recoverable issues or unexpected conditions  
- **Error**: Use for errors that prevent normal operation  
- **Critical**: Reserve for severe errors that might crash the app  

### 2. Use Categories

Always specify a category to make logs easier to filter and analyze:

```swift
// Good
Logger.info("User profile updated", category: "Profile")

// Less helpful
Logger.info("User profile updated")
```

### 3. Include Context

Provide meaningful context in log messages:

```swift
// Good
Logger.error("Failed to load workbook \(workbookId): \(error.localizedDescription)", 
            category: "PDF")

// Less helpful
Logger.error("Load failed")
```

### 4. Avoid Sensitive Information

Never log sensitive user data:

```swift
// Bad
Logger.info("User password: \(password)")

// Good
Logger.info("User authentication attempted for email: \(email)")
```

### 5. Use Pre-defined Categories

When possible, use the pre-defined category extensions:

```swift
// Preferred
Logger.Network.request(url, method: "POST")

// Less consistent
Logger.info("Making POST request to \(url)", category: "Network")
```

---

## Integration with Feedback System

The logging system is automatically integrated with the feedback system. When users submit feedback:

- The last 100 logs are automatically included  
- Logs are formatted as structured JSON  
- Device information is captured  
- Summary statistics are calculated  

This helps developers understand the app state when issues occurred.

---

## Example: Complete Logging Flow

```swift
class PDFViewController: UIViewController {
    override func viewDidLoad() {
        super.viewDidLoad()
        Logger.AppLifecycle.viewAppeared("PDFViewController")
        
        loadPDF()
    }
    
    func loadPDF() {
        Logger.PDF.documentLoaded(workbookId)
        
        do {
            let pdfData = try loadPDFData()
            Logger.info("PDF loaded successfully: \(pdfData.count) bytes", 
                       category: "PDF")
        } catch {
            Logger.error("Failed to load PDF: \(error.localizedDescription)", 
                        category: "PDF")
            showErrorAlert()
        }
    }
    
    @IBAction func submitFeedback() {
        Logger.UserAction.buttonTapped("Submit Feedback")
        
        // The feedback system will automatically include recent logs
        feedbackManager.showFeedback()
    }
}
```

---

## Performance Considerations

- Logging has minimal performance impact  
- Log calls are thread-safe using concurrent queues  
- The circular buffer prevents unbounded memory growth  
- Logs are only formatted when retrieved, not when stored  

---

## Summary

The ReaderIOS logging system provides:

- Easy-to-use static interface  
- Multiple severity levels  
- Categorized logging  
- Automatic integration with feedback  
- Thread-safe operation  
- Bounded memory usage  

By following these guidelines, you can effectively use logging to debug issues, monitor app behavior, and provide better support to users.
