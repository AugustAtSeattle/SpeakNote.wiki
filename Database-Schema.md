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


## Note Categories

### Standard Categories
1. **Work**: Notes related to professional tasks, meetings, or work-related reminders.
2. **Personal**: Notes for personal reminders, events, or tasks.
3. **Education**: Notes for academic or study-related content.
4. **Health**: Notes related to health appointments, fitness schedules, etc.
5. **Travel**: Notes about travel plans, itineraries, and related information.
6. **Family**: Notes involving family matters and activities.
7. **Social**: Notes related to social engagements and interactions.

### Additional Categories
1. **Financial**: For notes related to budgeting, investments, and financial planning.
2. **Hobbies**: For notes about personal hobbies or leisure activities.
3. **Shopping**: Lists or reminders for shopping and groceries.
4. **Recipes**: For keeping track of cooking recipes and culinary ideas.
5. **Technology**: Notes on tech-related topics and learnings.
6. **Career Development**: For notes about professional growth and job search.
7. **Spiritual/Religious**: Notes on religious activities and spiritual practices.

