
 https://roadmap.sh/projects/js-grade-report-generator

# 📊 Grade Report Generator

A simple JavaScript script designed to automatically generate student grade reports based on their test scores.

## 🚀 Features

- **Score to Grade Conversion (`getLetterGrade`)**:
  - `90 - 100` $\rightarrow$ **A**
  - `80 - 89` $\rightarrow$ **B**
  - `70 - 79` $\rightarrow$ **C**
  - `60 - 69` $\rightarrow$ **D**
  - `< 60` $\rightarrow$ **F**
- **Pass Verification (`hasPassed`)**: Returns `true` for scores of 60 points or higher.
- **Feedback Generation (`getFeedback`)**: Returns a personalized message based on the letter grade.
- **Report Assembly (`createGradeReport`)**: Creates a structured object containing the student's complete summary.

## 📋 Usage Example

```javascript
console.log(createGradeReport('Ava', 92));
console.log(createGradeReport('Noah', 48));
