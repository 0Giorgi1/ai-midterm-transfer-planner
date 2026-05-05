# Academic Transfer Planner

## Overview

This project is a simple web application that helps a student plan a transfer from one academic program to another. The application displays all courses of the student and shows which courses have been passed and which are currently in progress. 

After selecting a target program, the application generates an equivalency table that maps completed courses to similar courses in the selected program.

---

## Features

- Displays all courses from the current program
- Shows course status (Yes / No)
- Allows selection of a target program
- Generates equivalency table on button click
- Only includes passed courses in transfer results
- Shows "N/A" when no equivalent course is found

---

## Equivalency Algorithm

The equivalency between courses is determined using a rule-based approach.

Each course is checked based on keywords in its name. The system uses simple string matching to find similarities between courses.

For example:

- Courses containing **"Programming"** are mapped to programming-related courses
- Courses containing **"Algorithms"** are mapped to "Algorithms and Data Structures"
- Courses containing **"Physics"** are mapped to "Basics of Physics"
- Courses containing **"Calculus"** are mapped to "Calculus I/II/III"
- Courses containing **"Networks"** are mapped to networking-related courses

Each target program has its own mapping logic:

- **Computer Engineering** focuses on programming, systems, and data-related courses
- **Civil Engineering** focuses on physics, mathematics, and engineering basics

- **Electrical and Electronics Engineering** focuses on circuits, systems, and hardware-related topics

If no reasonable match is found, the system assigns:

N/A

This ensures that all passed courses are included in the result, even if no equivalent exists.

---

## Improvement Plan (Future Work)

The current system uses simple keyword matching, which is limited and not fully accurate.

A more advanced system can be implemented using AI and automatic syllabus comparison.

### Proposed Algorithm

1. **Load course syllabi**
   - Collect detailed course descriptions for both programs
   - Include topics, learning outcomes, and keywords

2. **Text preprocessing**
   - Convert text to lowercase
   - Remove unnecessary words (stopwords)
   - Extract important keywords

3. **Feature extraction**
   - Use techniques like TF-IDF or embeddings
   - Represent each course as a vector

4. **Similarity calculation**
   - Compute similarity between courses using cosine similarity
   - Compare each course with all courses in the target program

5. **Matching**
   - Select the course with the highest similarity score
   - If similarity is below a threshold → assign "N/A"

6. **Output**
   - Automatically generate equivalency table

### Role of AI

AI models (such as NLP models) can understand course content beyond keywords. This allows:

- More accurate matching between courses
- Understanding of context and topics
- Better handling of different naming conventions

---

## Conclusion

This project demonstrates a basic approach to solving course equivalency problems. While the current implementation is simple, it provides a clear foundation for more advanced AI-based solutions in the future.