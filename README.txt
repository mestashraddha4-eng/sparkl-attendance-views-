SPARKL / SHISUI — TASK 3, SUBTASK 2
Monthly and Yearly Attendance Views

Files:
- SparkL_Task3_Subtask2_Attendance_Views.html : complete working prototype
- task2_students_source.json : source student records with simulated attendance sample entries.

Attendance view behavior:
- Select a student and open the Attendance tab.
- Choose Monthly view to select a month and see only that month's dated entries.
- Choose Yearly view to see all dated entries for the selected academic year.
- Totals (sessions recorded, attended, missed and attendance rate) are calculated from the displayed entries.
- Present means attended; Absent means missed.
- Student A has 22 illustrative sample sessions for 2026-27: 19 attended and 3 missed.
- October, November and December 2026 contain sample entries; other months show a helpful empty state.
- Students without attendance entries show a helpful empty state.
- Add attendance entries to test how monthly and yearly entries/totals update. Entries are stored in this browser using localStorage.
- Duplicate dates are rejected and dates are checked against the selected academic-year range.

Data notes:
- All student records and attendance entries are simulated.
- Existing Task 2 student identities, centre mappings and academic records are retained.
- SparkL skill-grade method is not changed; this task only adds attendance views.
- Academic-year boundaries should be confirmed against the project's official convention before production use.
