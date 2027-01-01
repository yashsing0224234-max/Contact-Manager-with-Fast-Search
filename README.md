# Contact Manager with Fast Search

A console contact directory written in Java 21 for a data structures assignment (PS No. 73). Each contact has a name, a unique 10-digit phone number and an optional email.

## Features

- Add, update and delete contacts
- Look up a contact by phone number
- Find contacts by full name (case-insensitive)
- Show contacts in name order, ascending or descending
- Save to and load from a text file (`codebase/contacts.txt`)

## Data structures

- `HashMap<String, Contact>` for phone lookups (average O(1))
- A binary search tree (`NameBST`) indexing contacts by name
- A list (`ContactList`) that keeps insertion order
- Insertion sort on a copy of the list for sorted output

## Run

Needs JDK 21.

```sh
cd codebase
javac -encoding UTF-8 -d out -sourcepath . Main.java ProjectDemo.java
java -cp out Main
```

Run it from `codebase` so it finds the sample `contacts.txt`. Option 8 saves and exits.

## Tests

```sh
java -cp out ProjectDemo
```

Runs the four assignment test cases. A passing run ends with `4 of 4 cases passed.`

## Files

| Path | Contents |
| --- | --- |
| `codebase/` | Java source and sample data |
| `documentation/` | Project report (.docx) and presentation (.pptx) |
