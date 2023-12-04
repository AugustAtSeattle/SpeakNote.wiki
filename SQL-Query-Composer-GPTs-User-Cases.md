# SQL Query Composer GPTs User Cases

This page demonstrates specific user cases for the SQL Query Composer GPTs in the SpeakNote application. The Composer interprets plain text inputs and converts them into SQL queries, formatted in JSON, for efficient database operations.

SQL Query Composer GPTs : [GPTs](https://chat.openai.com/g/g-wY1oi4yWI-sql-query-composer-for-speaknote)

## Overview

The SQL Query Composer GPTs are key to enabling users to add notes to the SpeakNote app using natural language. The system interprets this input and formulates appropriate SQL queries in a structured JSON format.

## User Cases

### User Case 1: Adding a Meeting Note
- **Input**: "Meeting tomorrow at 10 AM"
- **Output**: 
  ```json
  {
    "query": "INSERT INTO notes (note, createDate, deadline) VALUES ('Meeting tomorrow at 10 AM', CURRENT_DATE, CURRENT_DATE + INTERVAL '1 day')"
  }

### User Case 2: Logging Personal Notes
- **Input**: "My son weighs 100 pounds"
- **Output**: 
  ```json
  {
    "query": "INSERT INTO notes (note, createDate) VALUES ('My son weighs 23 pounds', CURRENT_DATE)"
  }

### User Case 3: Adding a Shopping Task
- **Input**: "Buy two dozens eggs from Costco"
- **Output**: 
  ```json
  {
    "query": "INSERT INTO notes (note, createDate) VALUES ('Buy two dozens eggs from Costco', CURRENT_DATE)"
  }

## Benefits

- **Simplicity**: Users can add notes in a conversational manner without worrying about formatting.
- **Efficiency**: Automating query generation streamlines the note-adding process.
- **Accuracy**: The system accurately translates varied inputs into the appropriate SQL queries.

## Future Enhancements

- **Expanding Query Types**: Broaden the range of queries that can be interpreted and formatted.
- **Contextual Understanding**: Enhance the system to better understand and categorize the context of notes.
