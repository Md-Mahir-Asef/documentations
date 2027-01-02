## SQL and Database Interview Questions
1. You have a `users` table and a `quiz_attempts` table. Write an SQL query to find the top 5 users by average score, counting only those with at least 3 attempts.

Answer:

I'm assuming that I have a `users` table and a `quiz_attempts` table in the database, and they have the following fields.

```mermaid
erDiagram
    USER {
        int user_id
        int[] attempted_quizes
    }
    QuizAttempts {
        int attempt_id
        int user_id
        int score
    }
```

```sql
SELECT u.user_id, AVG(q.score) AS avg_score
FROM users u
JOIN quiz_attempts q ON q.user_id = u.user_id
GROUP BY u.user_id
HAVING COUNT(*) >= 3
ORDER BY avg_score DESC
LIMIT 5;
```

GROUP BY groups the rows by user_id and applies the aggregate function (AVG) to them.

HAVING is the WHERE clause for GROUP BY.

2. How would you rename a column that the live application is using?

Answer:

I would use the following step-by-step process.
- Add the new column.
- Write to both columns, then copy the old data across.
- Switch reads to the new column.
- Stop using the old column (make it nullable first if it's required), then drop it.
