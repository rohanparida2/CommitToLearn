# File I/O

Python can be used to perform operations on a file (read and write data).

## 1. Types of Files

- **Text files:** `.txt`, `.log`, `.py`, `.csv` etc.
- **Binary files:** `.docx`, `.mp4`, `.mov`, `.png`, `.jpeg` etc.

## 2. Open, Read and Close a File

We have to open a file before reading or writing. The default mode is read mode.

```python
f = open("demo.txt", "r")    # opening a file
data = f.read()              # reading a file
print(data)
print(type(data))            # <class 'str'>
f.close()                    # closing a file
```

Suppose `demo.txt` contains:

```text
I am learning
Python
```

## 3. File Modes

| Mode | Meaning | Use |
|---|---|---|
| `'r'` | Read (default) | Open for reading |
| `'w'` | Write | Overwrites the file, creates it if missing |
| `'x'` | Create | Creates a new file for writing, fails if it exists |
| `'a'` | Append | Adds content at the end, creates the file if missing |
| `'b'` | Binary mode | For images, videos etc. |
| `'t'` | Text mode (default) | For text files |
| `'+'` | Update | Allows both reading and writing |

## 4. Reading from a File

### read()

Reads the entire file, or a given number of characters.

```python
f = open("demo.txt", "r")
print(f.read(5))    # I am  (first 5 characters, including spaces)
f.close()
```

### readline()

Reads one line at a time.

```python
f = open("demo.txt", "r")
line1 = f.readline()
print(line1)    # I am learning (then a blank line, due to \n)
line2 = f.readline()
print(line2)    # Python
line3 = f.readline()
print(line3)    # empty string once the file has ended
f.close()
```

### readlines()

Reads all lines at once into a list, one line per element.

```python
f = open("demo.txt", "r")
lines = f.readlines()
print(lines)    # ['I am learning\n', 'Python']
f.close()
```

## 5. Writing to a File

Opening in `"w"` mode erases the old content.

```python
f = open("demo.txt", "w")
f.write("this is a new line")
f.close()
```

## 6. Appending to a File

Opening in `"a"` mode adds content at the end. The old text stays.

```python
f = open("demo.txt", "a")
f.write("\nthis is a new line")    # \n starts a new line
f.close()
```

## 7. More File Modes

- **`r+`**: read and write. The pointer starts at the beginning.
- **`w+`**: read and write. Creates the file, or truncates it if it exists.
- **`a+`**: read and write. Creates the file if missing. The pointer starts at the end.

### r+ example

```python
# demo.txt: "I am learning\nPython"
f = open("demo.txt", "r+")
f.write("abc")
print(f.read())    # m learning, then Python
f.close()
# demo.txt: "abcm learning\nPython"
```

### w+ example

```python
f = open("demo.txt", "w+")
print(f.read())    # blank, the file was truncated
f.close()
```

### a+ example

```python
# demo.txt is empty
f = open("demo.txt", "a+")
print(f.read())    # blank, pointer is at the end
f.write("abc")
f.close()
# demo.txt: "abc"
```

### Summary

| Mode | Operations | Pointer | Truncates? |
|---|---|---|---|
| `r+` | Read + overwrite | Start | No |
| `w+` | Read + write | Start | Yes |
| `a+` | Read + append | End | No |

## 8. with Syntax

The `with` statement closes the file automatically, so the code is clean.

```python
with open("demo.txt", "r") as f:
    data = f.read()
    print(data)
```

## 9. Deleting a File

A **module** (like a code library) is a file written by another programmer that generally has functions we can use. The `os` module can delete files.

```python
import os
os.remove("sample.txt")    # the file must exist
```

## 10. Practice Questions

**Q1. Create `practice.txt` and add data to it.**

```python
with open("practice.txt", "w") as f:
    f.write("Hi everyone\nwe are learning File I/O\n")
    f.write("using Java.\nI like programming in Java.")
```

**Q2. Replace all occurrences of "Java" with "Python".**

```python
with open("practice.txt", "r") as f:
    data = f.read()

new_data = data.replace("Java", "Python")
print(new_data)

with open("practice.txt", "w") as f:
    f.write(new_data)
```

**Q3. Check whether the word "learning" exists in the file.**

```python
def check_for_word():
    word = "learning"
    with open("practice.txt", "r") as f:
        data = f.read()
        if data.find(word) != -1:
            print("FOUND")
        else:
            print("NOT FOUND")

check_for_word()    # FOUND
```

**Q4. Find the first line where "learning" occurs. Return -1 if not found.**

```python
def check_for_line():
    word = "learning"
    data = True
    line_no = 1
    with open("practice.txt", "r") as f:
        while data:
            data = f.readline()
            if word in data:
                return line_no
            line_no += 1
    return -1

print(check_for_line())    # 2
```

**Q5. Count the even numbers in a comma-separated file.**

```python
with open("practice.txt", "w") as f:
    f.write("1, 2, 76, 84, 90, 101")

# Method 1: build each number character by character
with open("practice.txt", "r") as f:
    data = f.read()

count = 0
num = ""
for ch in data + ",":    # extra comma so the last number is included
    if ch == ",":
        if int(num) % 2 == 0:
            count += 1
        num = ""
    else:
        num += ch
print(count)    # 4

# Method 2: using split()
count = 0
for val in data.split(","):
    if int(val) % 2 == 0:
        count += 1
print(count)    # 4
```

## 11. Writing a List to a File

```python
students = ["Ravi", "Meena", "Dinesh"]
with open("students.txt", "w") as file:
    for student in students:
        file.write(student + "\n")
```

```python
fruits = ["Apple\n", "Banana\n", "Mango\n"]
with open("fruits.txt", "w") as f:
    f.writelines(fruits)
```

`writelines()` does not add line breaks. Without `\n`, the file would contain `AppleBananaMango`.

## 12. Processing Each Line

Suppose `students.txt` contains Amit, Riya and Kushi on separate lines.

```python
with open("students.txt", "r") as f:
    for line in f:
        print("Student:", line.strip())
```

`strip()` removes whitespace, including `\n`, from both ends of a line. Without line breaks, the output would be `Student: AmitRiyaKushi`.