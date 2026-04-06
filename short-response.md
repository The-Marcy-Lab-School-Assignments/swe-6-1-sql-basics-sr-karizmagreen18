# Short Response: SQL Basics

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

What is a database? Why do we use one instead of storing data in a JavaScript array on your server?

**Your answer:**

---
A database is a structured collection of data organized for easy retrieval, like a filing cabinet, while the actual files on your computer are where the data is stored.
We use a database instead of a JavaScript array because a database stores data in actual files on your computer, making it persistent, scalable, and easy to retrieve, while a JavaScript array is temporary and gets reset when the server restarts.A database is better when you have a lot of data because it’s designed for efficient retrieval, even at large scale.


## Question 2

What is a primary key? Why does every table need one?

**Your answer:**

---
A primary key combines NOT NULL and UNIQUE to ensure every row has a value and is uniquely identified. Every table needs a primary key so each row can be uniquely identified, which makes it easier to retrieve, update, and manage data without confusion or duplicates.



## Question 3

In one sentence, describe what this query does in plain English:

```sql
SELECT * FROM books WHERE genre = 'fiction' ORDER BY year DESC LIMIT 5;
```

Aim for something like: *"It returns the 5 most recently published fiction books."*

**Your answer:**

--- It returns 5 recent fiction books from highest to lowest.

## Question 4

Why is it dangerous to run `DELETE FROM books` without a `WHERE` clause? What does it actually do?

**Your answer:**

---
Running DELETE FROM books without a WHERE clause means you are deleting every row in the books table. It’s like telling someone “Throw away all the books on this shelf” without specifying which ones. Instead of removing one book, they clear the entire shelf.Running DELETE FROM books without a WHERE clause removes all rows in the table, because there is no condition to limit what gets deleted.
## Question 5

What is the difference between `ORDER BY` and `LIMIT`? Could you use one without the other? Give an example to support your answer.

**Your answer:**
ORDER BY sorts what is being requested, like from the highest number of listeners to the lowest on Spotify, or from oldest to newest music. LIMIT restricts the number of results returned; for example, if I only wanted 3 songs, I would use LIMIT 3.

