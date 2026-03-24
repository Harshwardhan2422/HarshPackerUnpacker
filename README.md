📦 File Packer & Unpacker (Java)

📌 Project Description

This project is a custom File Packer and Unpacker system developed in Java.
It combines multiple ".txt" files into a single packed file and later extracts them back to their original form.

This project demonstrates concepts of:

- File Handling
- Streams (FileInputStream / FileOutputStream)
- Directory Traversal
- Data Processing

---

🚀 Features

- Pack multiple ".txt" files into one file
- Store file metadata (name + size)
- Unpack files accurately
- Automatic folder creation ("Unpacked")
- Memory-efficient file handling

---

🛠 Technologies Used

- Java
- File I/O Streams
- OOP Concepts

---

📂 How It Works

🔹 Packing

1. User enters directory path
2. Program reads all ".txt" files
3. Stores:
   - File Name
   - File Size
   - File Data
4. Creates a single packed file

🔹 Unpacking

1. User provides packed file
2. Program reads metadata
3. Recreates all files inside "Unpacked" folder

---

▶️ How to Run

Step 1: Compile

javac FilePackerUnpacker.java

Step 2: Run

java FilePackerUnpacker

---

🧪 Sample Input

1
C:\MyFiles
output.pack

---

📁 Output

- Packed file: "output.pack"
- Extracted files in: "Unpacked/"

---

💡 Future Improvements

- Support all file types
- Add encryption 🔐
- Add compression (ZIP-like)
- GUI using Java Swing

---

🎯 Use Case

- Backup small text files
- Learn file handling deeply
- Mini project for placements

---

👨‍💻 Author

Harshwardhan Borale

---
