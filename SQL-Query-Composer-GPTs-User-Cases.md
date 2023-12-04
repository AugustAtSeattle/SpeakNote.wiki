# SQL Query Composer GPTs User Cases

This page explores the use cases of the SQL Query Composer GPTs in the SpeakNote application, with a focus on converting natural language inputs into SQL queries formatted as JSON. This feature allows for a seamless integration of GPT-powered natural language processing with the app's database management system.

## Overview

The SQL Query Composer GPTs are tasked with parsing and understanding user inputs in natural language and then translating these inputs into structured SQL queries. These queries are formatted in JSON, making them highly adaptable for various database operations within the SpeakNote app.

## Use Cases

### 1. Voice to SQL in JSON for Note Creation
- **Scenario**: A user dictates a new note.
- **Process**: Voice input is transcribed and passed to the GPT for interpretation.
- **Output**: GPT generates a JSON-formatted `INSERT` SQL query to add the note to the database.

   Example JSON Output:
   ```json
   {
     "action": "insert",
     "table": "notes",
     "data": {
       "subject": "Meeting Notes",
       "body": "Discuss project roadmap..."
     }
   }
