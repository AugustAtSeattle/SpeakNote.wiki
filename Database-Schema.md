# Database Schema

Below is the schema for the `notes` table in the SpeakNote application:

```sql
CREATE TABLE IF NOT EXISTS notes (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    subject TEXT NOT NULL,
    details TEXT NOT NULL,
    deadline DATE,  -- 'DATE' type, renamed from 'dueDate' to 'deadline'
    createDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP, -- Automatic timestamping
    location TEXT,
    category TEXT,
    status TEXT NOT NULL
);
```

# Note Categories

## Standard Categories
- **Work**: Notes related to professional tasks, meetings, or work-related reminders.
- **Personal**: Notes for personal reminders, events, or tasks.
- **Education**: Notes for academic or study-related content.
- **Health**: Notes related to health appointments, fitness schedules, etc.
- **Travel**: Notes about travel plans, itineraries, and related information.
- **Family**: Notes involving family matters and activities.
- **Social**: Notes related to social engagements and interactions.

## Additional Categories
- **Financial**: For notes related to budgeting, investments, and financial planning.
- **Hobbies**: For notes about personal hobbies or leisure activities.
- **Shopping**: Lists or reminders for shopping and groceries.
- **Recipes**: For keeping track of cooking recipes and culinary ideas.
- **Technology**: Notes on tech-related topics and learnings.
- **Career Development**: For notes about professional growth and job search.
- **Spiritual**: Notes on religious activities and spiritual practices.

# Note Status Descriptions

- **Completed**: The task or note is finished.
- **Pending**: The task or note is waiting to be started or done.
- **Unknown**: It's not clear what the status of the task or note is.
- **Recurring**: The task or note happens regularly, like weekly or monthly.

