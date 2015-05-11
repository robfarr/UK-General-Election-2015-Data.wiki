# About The Database
The database is included in SQLite3 format, it can be accessed using a number of libraries and applications including [PDO (PHP)](http://php.net/manual/en/book.pdo.php), [SQLite3 (Node.js)](https://github.com/mapbox/node-sqlite3) or using the [SQLite Browser GUI application](http://sqlitebrowser.org/).

The advantage to a relational database format is that it allows you to make advanced SQL queries to explore not just the data, but the links between the entities and attributes contained within the database.

This means that statistics, such as totals, averages and counts are not stored in the database. If you wish to find out any of these aggregates statistics you must use a SQL query. Some examples are listed below.


# Example Queries

### Finding The Candidates Within A Constituency
This snippet returns the candidate's name, party and the number of votes that they received within an individual constituency:

    SELECT Candidate.Name, Party.Name, Candidate.Votes
    FROM Candidate
    INNER JOIN Party ON Party.Name = Candidate.Party
    INNER JOIN Constituency ON Constituency.ONSID = Candidate.Constituency
    WHERE Constituency.Name = "St Austell & Newquay"
    ORDER BY Candidate.Votes DESC;

This will return a response table similar to:

    +-----------------+------------------+-------+
    | Steve Double    | Conservative     | 20250 |
    +-----------------+------------------+-------+
    | Stephen Gilbert | Liberal Democrat | 12077 |
    +-----------------+------------------+-------+
    | David Mathews   | UKIP             |  8503 |
    +-----------------+------------------+-------+
    | Deborah Hopkins | Labour           |  5150 |
    +-----------------+------------------+-------+
    | Steve Slade     | Green Party      |  2318 |
    +-----------------+------------------+-------+
    | Dick Cole       | Mebyon Kernow    |  2063 |
    +-----------------+------------------+-------+


### Counting The Number Of Votes That A Party Received
This snippet will count the number of votes that a party received throughout the whole country.

    SELECT SUM(Candidate.Votes)
    FROM Candidate
    INNER JOIN Party ON Party.Name = Candidate.Party
    WHERE Party = "Labour";

This will return a response similar to:

    9347326


### Counting The Number Of Voters In A Constituency
This snippet will count the number of votes received within a constituency.

    SELECT SUM(Candidate.Votes)
    FROM Candidate
    INNER JOIN Constituency ON Constituency.ONSID = Candidate.Constituency
    WHERE Constituency.Name = "St Austell & Newquay"

This will return a response similar to:
    
     50361

### Finding The Unreturned Deposits For Each Party
This snippet will return the value of the unreturned deposits for each party. A [deposit](http://www.parliament.uk/site-information/glossary/deposit/) of £500 is required for each candidate, this is returned if they secure at least 5% of the vote share in their constituency.

    SELECT Candidate.Party, "£" || (COUNT(Candidate.Name) * 500)
    FROM Candidate
    WHERE Candidate.Share <= 5
    GROUP BY Candidate.Party
    ORDER BY COUNT(Candidate.Name) DESC;

This will return a response similar to:

    +------------------+---------+
    | Green Party      | £223000 |
    +------------------+---------+
    | Liberal Democrat | £173000 |
    +------------------+---------+
    | Independent      |  £81500 |
    +------------------+---------+
    | TUSC             |  £67000 |
    +------------------+---------+
    |       ...        |   ...   |

***

Of course, there are many other uses for the SQLite data format over the flat file CSV and JSON formats.