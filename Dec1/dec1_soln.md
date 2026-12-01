The task is to capture given input of numbers, identify the most recurrent three numbers and multiply them accordingly.

# Understanding the Problem

- A list of integers is provided, potentially containing thousands/millions of entries.

The challenge requires us to 
  i) Read all the numbers
  ii) Count how many times each unique number appears
  iii) Find the 3 numbers with the highest frequencies
  iv) Multiply said 3 numbers
  v) Print the resulting unique ID.

# Concepts Used

- Hash Maps - Data Structures, also known as dictionary or associative array.
    A hash map is a a form of Hash Table data structure that usually holds a large number of entries. Using hash maps, we can add, search, add, modify and remove entries really fast. They are essentially used to find detailed info about something.

    By using associative arrays/dictionaries, we are implementing an abstract data type that can map keys to values.



# Algorithm in Pseudocode

START 
    
    READ numbers

    CREATE empty frequency map

    FOR each number:
        INCREMENT its frequency

    SORT numbers by frequency (descending)

    SELECT the first three IDs

    MULTIPLY the three IDs

    PRINT result

END


