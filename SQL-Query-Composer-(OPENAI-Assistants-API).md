# SQL Query Composer

This page demonstrates specific user cases for the SQL Query Composer GPTs in the SpeakNote application. The Composer interprets plain text inputs and converts them into SQL queries, formatted in JSON, for efficient database operations.

SQL Query Composer GPTs : [GPTs](https://chat.openai.com/g/g-wY1oi4yWI-sql-query-composer-for-speaknote)
OPENAI Assistants API: [GPTs](https://chat.openai.com/g/g-wY1oi4yWI-sql-query-composer-for-speaknote)

## Overview

The SQL Query Composer GPTs are key to enabling users to add notes to the SpeakNote app using natural language. The system interprets this input and formulates appropriate SQL queries in a structured JSON format.

## User Cases

### User Case 1: Adding a Meeting Note
- **Input**: "Meeting tomorrow at 10 AM"
- **Output**: 
  ```json
  {
    "query": "INSERT INTO notes (subject, details, createDate, deadline, category, status) VALUES ('Meeting Reminder', 'Meeting scheduled for tomorrow at 10 AM', CURRENT_TIMESTAMP, DATE('now', '+1 day'), 'Work', 'Pending')"
  }


### User Case 2: Logging Personal Notes
- **Input**: "My son weighs 100 pounds"
- **Output**: 
  ```json
  {
    "query": "INSERT INTO notes (subject, details, createDate, category, status) VALUES ('Son's Weight', 'My son weighs 100 pounds', CURRENT_TIMESTAMP, 'Health', 'Unknown')"
  }

### User Case 3: Query Personal Notes
- **Input**: "what's son weight?"
- **Output**: 
  ```json
  {
    "query": "SELECT details FROM notes WHERE category = 'Health' AND (subject = 'Son''s Weight' OR details LIKE '%son weighs%') ORDER BY createDate DESC LIMIT 1"
  }

### User Case 4: Adding a Shopping Task
- **Input**: "Buy two dozens eggs from Costco"
- **Output**: 
  ```json
  {
    "query": "INSERT INTO notes (subject, details, createDate, category, status) VALUES ('Grocery Shopping', 'Buy two dozens eggs from Costco', CURRENT_TIMESTAMP, 'Shopping', 'Pending')"
  }

### User Case 5: Adding a Fact
- **Input**: "Tundra's height 7 feet 2 with rack"
- **Output**: 
  ```json
  {
    "query": "INSERT INTO notes (subject, details, createDate, category, status) VALUES ('Tundra's Height', 'Tundra's height is 7 feet 2 inches with rack', CURRENT_TIMESTAMP, 'Personal', 'Unknown')"
  }

### User Case 6: Adding a recurring task
- **Input**: "Alice dance class every tuesday 2 pm"
- **Output**: 
  ```json
  {
    "query": "INSERT INTO notes (subject, details, createDate, category, status) VALUES ('Alice's Dance Class', 'Alice has dance class every Tuesday at 2 PM', CURRENT_TIMESTAMP, 'Personal', 'Recurring')"
  }

## Benefits

- **Simplicity**: Users can add notes in a conversational manner without worrying about formatting.
- **Efficiency**: Automating query generation streamlines the note-adding process.
- **Accuracy**: The system accurately translates varied inputs into the appropriate SQL queries.

## Future Enhancements

- **Expanding Query Types**: Broaden the range of queries that can be interpreted and formatted.
- **Contextual Understanding**: Enhance the system to better understand and categorize the context of notes.
