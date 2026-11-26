# 📌 Project Proposal (Draft)

## 📝 Project Title  
**StudySync: Weekly Assessment Insights & Study Guide Assistant**

---

## 🔍 Problem Statement  
- **The Issue:** Students juggle multiple quizzes, performance tasks, projects, and exams every week across different subjects. Because assessment schedules and coverage topics are often scattered across group chats, announcements, and notebooks, it is easy for students to miss upcoming deadlines, underestimate heavy workload weeks, or cram without structured review materials.  
- **Why It Matters:** Providing schoolmates with a single, organized tool that highlights urgent deadlines, summarizes workload distribution across subjects, and generates quick topic-based study guides helps students manage their time effectively, reduce academic stress, and improve assessment readiness.  
- **Connection to the Dataset:** Our program reads a structured JSON dataset (`assessments.json`, stored in `/data`) containing weekly assessment records—including fields such as `id`, `subject`, `title`, `type` (Quiz, Exam, Performance Task), `due_date`, `difficulty`, `status`, and `study_topics`—to generate both deadline reminders and workload insights for students.  

---

## 🎯 Project Objectives  
- **Objective 1:** To parse, filter, and summarize weekly assessment records from a structured JSON dataset (`assessments.json`) using Python.  
- **Objective 2:** To help students gain meaningful academic insights—such as upcoming deadline urgency, assessment counts per subject, and workload difficulty trends—while providing quick topic-based study guides.  
- **Objective 3:** To apply core Computer Science 2 programming concepts, including JSON file handling (`json` module), lists and dictionaries, conditional logic, loops, and modular functions.  

---

## ⚙️ Planned Features  
- **Feature 1 (Weekly Workload Summary):** Display an overview dashboard showing total assessments for the week, completed vs. pending counts, completion rate, and the subject with the heaviest workload.  
- **Feature 2 (Filter & Search Assessments):** Allow users to filter and view assessments by subject name, assessment type (Quiz, Exam, Performance Task), or completion status.  
- **Feature 3 (Smart Deadline Reminders):** Automatically compare `due_date` values against the current date to flag overdue tasks and highlight urgent assessments due within the next 3 days, sorted by earliest deadline.  
- **Feature 4 (Study Guide Generator):** Allow the user to select an upcoming assessment by ID to display a structured study guide containing key `study_topics`, a step-by-step review checklist, and tailored preparation tips based on the assessment's difficulty level.  
- **Feature 5 (Progress & Status Updater):** Enable students to mark an assessment as `"Completed"` and save the updated record back to `assessments.json` so progress persists across sessions.  

---

## ⌨️ Planned Inputs and Outputs  

- **Inputs**  
  - Menu choice (`1`–`6`) to navigate dashboard features  
  - Subject name or assessment type for filtering (e.g., `"Computer Science 2"`, `"Quiz"`)  
  - Assessment ID (e.g., `"A01"`) to open its study guide or mark it as `"Completed"`  

- **Outputs**  
  - Formatted terminal dashboard displaying workload statistics (total assessments, subject breakdown, completion percentage, and average difficulty)  
  - Priority reminder list highlighting overdue and urgent upcoming assessments  
  - Structured study guide printout listing key review topics, study tips, and a preparation checklist for the selected assessment  

---

## 🧠 Logic Plan  

### Pseudocode  
```text
Load JSON file ("/data/assessments.json")
Scan records against current date to check for urgent deadlines (due within 3 days)

Display urgent deadline alert banner (if any exist)
Display menu of features:
  1. View Weekly Insights Summary
  2. View Upcoming Deadline Reminders
  3. Filter Assessments by Subject or Type
  4. Open Study Guide for an Assessment
  5. Mark an Assessment as Completed
  6. Exit Program

If user chooses "1", compute total/completed counts, busiest subject, and average difficulty
If user chooses "2", sort pending assessments by due date and highlight urgent/overdue items
If user chooses "3", prompt for subject or type and list all matching assessments
If user chooses "4", prompt for assessment ID and display its study topics and review checklist
If user chooses "5", prompt for assessment ID, update status to "Completed", and save to JSON file
Repeat until user chooses "6" to exit program
