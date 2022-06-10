Data Persistence:

How to save simple data using the SharedPreferences object. SharedPreferences object helps you save simple application data.  If your application needs to remember a preference the user has, there are several ways your app can do this each time it’s opened. You could save data to a file this can become tedious because the more information to be stored the more tedious the process becomes. You could also write text to a database which is overkill but still an alternative but using the SharedPreferences object saves data by using name/value pairs.
How to enable users to modify preferences using a PreferenceActivity class. PreferenceActivity is a specialized type of activity that displays a hierarchy of preferences to the user. To display the activity, you invoke it using the Intent object.
How the write and read files in internal and external storage. One way to save files to your Android is to write to the device’s internal storage. Another is to save them to an external storage such as a SD card. It also shows you how to create and use a SQLite database.
 

Content Providers:

What content providers are: Content providers are almost like a database and is used to share data across packages. However, they use different ways to store data. Android has some useful content providers such as:
Browser – stores data as bookmarks and history to name a couple.
CallLog – stores data as missed calls, call details and more.
Contacts – stores contacts
MediaStore – stores media files (audio, images, video)
Settings – stores device settings and preferences
How to use a content provider in Android – to use a content provider you specify the query string in the form of a Uniform Resource Identifier (URI), with an optional specifier for a particular row.
How to create and use your own content provider – when creating your own provider just extend the abstract ContentProvider class and override the various methods defined within it. 
 
https://www.ucertify.com/app/?func=ebook&chapter_no=0 

The following articles and blogs that were provided for our reading also discussed concepts that are important to app development, design, and database. 

Guide to app architecture: incorporates the best practices and recommended architecture for building strong, high-quality apps.
Mobile app user experiences - The Android OS then uses your app manifest file to decide how to integrate your app into the device's overall user experience.
Common architectural principles - you should design your app architecture to follow a few specific principles.
Separation of concerns
Drive UI from data models
Recommended app architecture - demonstrates how to structure your app where each application should have at least two layers and you can add an additional layer, the domain layer to simplify and reuse the interactions between the UI and data layers.:
UI layer
Data layer
Domain layer
Manage dependencies between components - Classes in your app depend on other classes to function properly. You can use either of the following design patterns to gather the dependencies of a particular class:
Dependency injection (DI)
Service locator
General best practices – Programming and Android apps are considered creative fields, with many ways to solve a problem therefore, the following recommendations are not mandatory.
Don't store data in app components.
Reduce dependencies on Android classes.
Create well-defined boundaries of responsibility between various modules in your app.
Expose as little as possible from each module.
Focus on the unique core of your app so it stands out from other apps.
Consider how to make each part of your app testable in isolation.
Persist as much relevant and fresh data as possible.
 
https://developer.android.com/topic/architecture#recommended-app-arch


How to choose the right mobile app database for your application: this blog introduces general criteria and use cases based on the criteria to choose the right database for building scalable and fast mobile apps.
Popular Mobile App Databases - Selecting the right database for your mobile applications is a big challenge. This article shares a list of some popular databases to build Android and iPhone apps.
General Criteria to Select Right Databases for Mobile Apps are things such as:
Structure, Size, Speed and Scale, Data Modeling, Data Security, and Support multiple mobile app platforms.

Selection Criteria Based on Use Cases such as data synchronization which is a critical part while developing a mobile application. You must carefully analyze the use cases for your application and know what applies best for each.
Best Practices for Working with Mobile App Databases – It is important to find the right database for your app and one that is flexible because apps are subject to change for one reason or another.  These criteria will help you determine what’s right for you.
 
https://www.simform.com/blog/mobile-app-developers-database-selection/

 
Android forensics: Automated data collection and reporting from a mobile device. This article is about the research done on a monitoring system for Android smartphones. It was developed to continuously collect many data sets of interest to incident responders, security auditors, proactive security monitors, and forensic investigators.
 
https://www.sciencedirect.com/science/article/pii/S1742287613000480

 
Save data using SQLite – This article in Google Guide for developers is about how saving data to a database is ideal for repeating or structured data, such as contact information. To do this you must define a schema and contract. Once you have defined how your database looks, you should create a database using an SQL helper. Then put information into a database and use query() to read information from your database. You can also delete, update, and debug your database. The following web page will give you more information when it comes to using SQLite.
 
https://developer.android.com/training/data-storage/sqlite