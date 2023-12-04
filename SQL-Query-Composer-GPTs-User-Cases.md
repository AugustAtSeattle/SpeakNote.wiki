# User Cases SQL Query Composer GPTs 

This page explores the use cases of the SQL Query Composer GPTs in the SpeakNote application, focusing on converting natural language inputs into SQL queries formatted as JSON. This feature allows for seamless GPT-powered natural language processing integration with the app's database management system.
SQL Query Composer GPTs : [GPTs](https://chat.openai.com/g/g-wY1oi4yWI-sql-query-composer-for-speaknote)
## Overview

The SQL Query Composer GPTs are tasked with parsing and understanding user inputs in natural language and then translating these inputs into structured SQL queries. These queries are formatted in JSON, making them highly adaptable for various database operations within the SpeakNote app.

## Use Cases

### 1. Voice to SQL in JSON for Note Creation
- **Scenario**: A user dictates a new note.
- **Input**: 
- **Output**: GPT generates a JSON-formatted `INSERT` SQL query to add the note to the database.
   ```json
   {
     "action": "insert",
     "table": "notes",
     "data": {
       "subject": "Meeting Notes",
       "body": "Discuss project roadmap..."
     }
   }
