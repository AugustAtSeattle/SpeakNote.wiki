# Database Schema

Below is the schema for the `notes` table in the SpeakNote application:

```sql
CREATE TABLE IF NOT EXISTS notes (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    subject TEXT NOT NULL,
    body TEXT NOT NULL,
    details TEXT,
    deadline DATE,  -- 'DATE' type, renamed from 'dueDate' to 'deadline'
    createDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP, -- Automatic timestamping
    location TEXT,
    category TEXT,
    status TEXT NOT NULL
);
