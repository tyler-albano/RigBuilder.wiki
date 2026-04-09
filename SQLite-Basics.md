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

## Step 3: Insert Data

```java
ContentValues values = new ContentValues();
values.put("name", "John Doe");

db.insert("users", null, values);
```

## Step 4: Read Data
```java
Cursor cursor = db.query("users", null, null, null, null, null, null);

while (cursor.moveToNext()) {
    String name = cursor.getString(cursor.getColumnIndex("name"));
}
cursor.close();
```

## Step 5: Update Data
```java
ContentValues values = new ContentValues();
values.put("name", "Jane Doe");

db.update("users", values, "id = ?", new String[]{"1"});
```

## Step 6: Delete Data
```java
db.delete("users", "id = ?", new String[]{"1"});
```