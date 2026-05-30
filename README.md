# Day 11: Library Management System Analysis with MongoDB

## Database: LibraryDB
Collections: books, members, borrowing, authors

## Queries Completed:

### Query 1: Most Popular Books
- The 3 Mistakes of My Life (2 borrows)
- The Alchemist (2 borrows)
- The Immortals of Meluha (2 borrows)

### Query 2: Currently Borrowed Books
- Books not yet returned to library
- 5 books currently with members

### Query 3: Most Active Members
- Members with highest borrow count
- Premium members borrow more frequently

### Query 4: Genre Popularity
- Most popular genre: Fiction/Mythology
- Least popular genre: Romance

### Query 5: Least Borrowed Books
- Books borrowed only once
- Need marketing for these books

## Key Insights:
1. 100% of books have been borrowed at least once
2. Premium members are 3x more active
3. Fiction genre has highest circulation
4. Average borrow period: 8-10 days

## Technology:
- MongoDB Compass
- Aggregation Pipeline
- $lookup, $group, $match, $project
