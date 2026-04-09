# Android SQLite Basics

## Overview

In Android development, apps often need a way to store data on the device. One way to do this is by using SQLite, which is a built-in database system.

---

## When Should You Use SQLite?

- Store data locally  
- Work offline  
- Use structured data (tables)

---

## Steps

### Step 1: Create a Database Helper

```java
public class MyDatabaseHelper extends SQLiteOpenHelper {

    private static final String DATABASE_NAME = "my_database.db";
    private static final int DATABASE_VERSION = 1;

    public MyDatabaseHelper(Context context) {
        super(context, DATABASE_NAME, null, DATABASE_VERSION);
    }

    @Override
    public void onCreate(SQLiteDatabase db) {
        db.execSQL("CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT)");
    }

    @Override
    public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
        db.execSQL("DROP TABLE IF EXISTS users");
        onCreate(db);
    }
}

```

## Step 2: Open the Database

```java
SQLiteDatabase db = dbHelper.getWritableDatabase();
```