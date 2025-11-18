# -Inserting Data

// Gets a writable instance of the database so we can insert/update/delete.
SQLiteDatabase db = helper.getWritableDatabase();

// Holds the values for a new row as key–value pairs (column name → value).
ContentValues values = new ContentValues();

// Puts the string "Marcus" into the "name" column.
values.put("name", "Marcus");
// Puts the string "marcus@example.com" into the "email" column.
values.put("email", "marcus@example.com");

// Inserts the new row into the "users" table. The method returns the new row ID.
long newRowId = db.insert("users", null, values);


# -Querying Data

// Gets a readable instance of the database so we can run SELECT queries.
SQLiteDatabase db = helper.getReadableDatabase();

// Runs a query on the "users" table.
// The 'null' arguments mean "select all columns" and "no WHERE clause, grouping, or sorting".
Cursor cursor = db.query(
        "users",   // Table name.
        null,      // Columns to return (null = all columns).
        null,      // Selection (WHERE clause).
        null,      // Selection args for the WHERE clause.
        null,      // Group by.
        null,      // Having.
        null       // Order by.
);

// Iterates over each row of the result set.
while (cursor.moveToNext()) {
    // Looks up the index of the "name" column in the current cursor.
    int nameIndex = cursor.getColumnIndex("name");
    // Reads the value of the "name" column for this row.
    String name = cursor.getString(nameIndex);
    // You could use 'name' here, such as logging or displaying it.
}

// Always close the cursor when you’re done to free resources.
cursor.close();


# -Updating Data

// Prepares a set of new values for the row we want to update.
ContentValues values = new ContentValues();
// Changes the email column value for the targeted user.
values.put("email", "newemail@example.com");

// Updates the "users" table where the name column equals "Marcus".
int rowsUpdated = db.update(
        "users",              // Table name.
        values,               // New values.
        "name = ?",           // WHERE clause with placeholder.
        new String[]{"Marcus"}// Value that fills the '?' in the WHERE clause.
);



# -Deleting Data

// Deletes rows from "users" where the name column equals "Marcus".
int rowsDeleted = db.delete(
        "users",              // Table name.
        "name = ?",           // WHERE clause.
        new String[]{"Marcus"}// Arguments for the WHERE clause.
);
