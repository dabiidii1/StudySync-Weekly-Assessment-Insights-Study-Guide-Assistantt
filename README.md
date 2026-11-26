# 📊 StudySync: Weekly Assessment Insights & Study Guide Assistant

StudySync is a Python-based Data Insights Dashboard built for Computer Science 2 to help students track weekly quizzes, exams, and performance tasks, spot heavy workload subjects, and review structured study guides before deadlines.

## 📂 Repository Structure
* `/data/assessments.json` — Weekly assessment dataset containing subjects, types, due dates, difficulty ratings, completion status, and review topics.
* `/docs/proposal_template.md` — Full project proposal, objectives, planned features, and program logic plan.
* `README.md` — Project overview and setup guide.

## ⚙️ Key Features
1. **Weekly Workload Summary:** Displays total assessments, completed vs. pending counts, completion rate, and the subject with the heaviest workload.
2. **Filter & Search Assessments:** Filters tasks by subject, assessment type (Quiz, Exam, Performance Task), or status.
3. **Smart Deadline Reminders:** Flags overdue assessments and tasks due within the next 3 days, sorted by earliest due date.
4. **Study Guide Generator:** Generates a quick review guide with key topics and preparation tips for any selected assessment.
5. **Progress & Status Updater:** Marks assessments as `Completed` and saves changes back to `assessments.json`.

