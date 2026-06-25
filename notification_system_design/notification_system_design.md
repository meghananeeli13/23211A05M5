Stage 1
    REST Api

    GET /notifications

    Response:
    {
        "notifications:[
            {
                "ID":"b283218f-ea5a-4b7c-93146",
                "Type":"Result",
                "Message":"Midsem",
                "TimeStamp":"2026-06-25 15:02:05"
            }
        ]
    }
    Create Notification
    POST /notifications

    Request
    {
    "Type": "Placement",
    "Message": "Amazon Hiring Drive"
    }

    Delete Notification
    DELETE notifications/{id}
Stage 2
    DataBase Choice :
    i would use PostgreSQL because it can handle large amounts of data and supports indexing.
    
    DataBase Schema:
    Students Table

        CREATE TABLE students (
        id BIGSERIAL PRIMARY KEY,
        name VARCHAR(100),
        email VARCHAR(100) UNIQUE);
    Notifications Table
        CREATE TABLE Notifications (
            id UUID PRIMARY KEY, student_id BIGINT REFERENCES students(id), type VARCHAR(20), message TEXT, is_read BOOLEAN DEFAULT FALSE, created_at TIMESTAMP DEFAULT NOW()
        )
    problems :
    1.fectching all the notifications at once may be slow
    2.fetching a single query may take long time if the nofications ar so many (in millions).

    solutions:
    1.use Pagination
    2.optimize database queries.
Stage 3
    YES. Given query is correct and it correctly retrieves unread notifications for a student and sorts them from newest to oldest.

    
    but it may be slow as the table can contains large number of notifications and it can be optimized using indexing.