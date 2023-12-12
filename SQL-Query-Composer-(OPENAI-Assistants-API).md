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
    "query": "INSERT INTO notes (subject, details, createDate, deadline, category, status) VALUES ('Meeting Reminder', 'Meeting scheduled for tomorrow at 10 AM', '2024-03-15 15:45:30', '2024-03-16 10:00:00', 'Work', 'Pending')",
    "description": "There is a meeting on march 16 2024 10 am"
  }


### User Case 2: Logging Personal Notes
- **Input**: "My son weighs 100 pounds"
- **Output**: 
  ```json
  {
    "query": "INSERT INTO notes (subject, details, createDate, category, status) VALUES ('Son's Weight', 'My son weighs 100 pounds', '2024-03-13 15:47:30', 'Health', 'Unknown')",
    "description": "Your son weighed 100 pounds on 2024 March 13."
  }

### User Case 3: Query Personal Notes
- **Input**: "what's son weight?"
- **Output**: 
  ```json
  {
    "query": "SELECT details FROM notes WHERE category = 'Health' AND (subject = 'Son''s Weight' OR details LIKE '%son weighs%') ORDER BY createDate DESC LIMIT 1",
    "description": "what's son weight?"
  }

### User Case 4: Adding a Shopping Task
- **Input**: "Buy buy buy two dozens egg from Costco"
- **Output**: 
  ```json
  {
    "query": "INSERT INTO notes (subject, details, createDate, category, status) VALUES ('Grocery Shopping', 'Buy two dozens eggs from Costco', '2024-03-15 15:45:30', 'Shopping', 'Pending')",
    "description": "Buy two dozen eggs from Costco"
  }

### User Case 5: Adding a Fact
- **Input**: "Tundra's height 7 feet 2 with rack"
- **Output**: 
  ```json
  {
    "query": "INSERT INTO notes (subject, details, createDate, category, status) VALUES ('Tundra's Height', 'Tundra's height is 7 feet 2 inches with rack', '2022-03-15 22:45:30', 'Personal', 'Unknown')",
    "description": "Tundra's height 7 feet 2 with rack"
  }

### User Case 6: Adding a recurring task
- **Input**: "Alice dance class every tuesday 2 pm"
- **Output**: 
  ```json
  {
    "query": "INSERT INTO notes (subject, details, createDate, category, status) VALUES ('Alice's Dance Class', 'Alice has dance class every Tuesday at 2 PM', '2012-03-15 22:45:30', 'Personal', 'Recurring')",
    "description": "Alice's Dance Class every Tuesday at 2 PM"
  }

## Benefits

- **Simplicity**: Users can add notes in a conversational manner without worrying about formatting.
- **Efficiency**: Automating query generation streamlines the note-adding process.
- **Accuracy**: The system accurately translates varied inputs into the appropriate SQL queries.

## Future Enhancements

- **Expanding Query Types**: Broaden the range of queries that can be interpreted and formatted.
- **Contextual Understanding**: Enhance the system to better understand and categorize the context of notes.
