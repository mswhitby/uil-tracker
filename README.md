# UIL Results Explorer

A standalone, read-only, local-first dashboard for UIL written competition results. No build process, package installation, external library, server, API key, or subscription is required.

## Start

1. Open `index.html` in a desktop browser (Chrome, Firefox, Edge or Safari).
2. Open the Results tab of your private Google Sheets master and download it as CSV.
3. Select **Import master CSV**. Explore the six tabs and use the global filters.
4. When the master CSV has new administrations, import the updated file. It replaces the active dataset; it does not append or modify the source.

The app does not connect to Google Drive automatically. It does not store files in localStorage, cookies, or an external database. Close the tab or select Clear data when finished. Browser/OS file history and device access are outside the application's control. Use a trusted device and comply with school student-data policies.

## Views

- Overview: Student Scoreboard with Overall and Per Meet modes, response distribution, possible points recovered by topic (theoretical, not predicted). Overall sums selected records per student; Per Meet ranks participants within each selected administration in chronological order when dates are known. Topic and question format filters may produce partial-exam scores.
- Students: student-by-administration results and student/topic matrix.
- Growth: one chart and synchronized student-by-meet comparison table with a metric dropdown (Score, Correct, Incorrect, Attempt Accuracy, Attempt Rate). Score defaults to recorded net points; correct/incorrect are counts. Full imported exams are used for matching student-meet pairs, even under topic/format filters. Missing observations stay gaps; unknown dates cause ID ordering with a warning. A single administration is not a trend.
- Topics: topic performance, skill detail and clickable student/topic matrix.
- Questions: each administration/question separately, sorted by correct rate, skip rate or question number.
- Records: searchable, paginated source details and recorded results, including grading exceptions.

Global filters: School Year, Administration, Student, Grade, Primary Topic, Question Format. Each dropdown supports multiple checkbox selections (OR within a filter, AND across filters); an empty selection means All. Reset Filters clears every selection. Heatmap drilldowns replace the Student and Primary Topic selections with the selected cell. Export filtered CSV exports the global filter selection (not the Records-only search/outcome or inspected question). Formula-like text fields are prefixed with an apostrophe for spreadsheet safety; exports are analysis extracts, not replacements for the master CSV.

## Data contract

One row per `(administration_id, student_id, question_number)`. Required columns match the existing master CSV: school_year, administration_id, administration_name, administration_date, student_id, student_name, grade_at_administration, question_number, question_type, primary_topic, secondary_topic, skill, student_answer, official_answer, result, points_earned, points_possible. Optional source fields are preserved. Use Correct, Incorrect, Skipped. No row for an absent student. Dates should be YYYY-MM-DD or blank. Keep persistent student IDs consistent across years. Duplicate keys, missing required columns, malformed CSV and invalid score/outcome pairs reject import. Import validation does not independently establish whether an administration has a complete set of questions, whether names are spelled correctly, or whether recorded grading agrees with the answer key.

Accuracy = correct / attempted; coverage = attempted / recorded; correct rate = correct / recorded; score percentage = net points / available points. Negative scores remain negative; undefined rates show a dash. Cross-test comparisons are not difficulty-adjusted. Topic labels are those in the CSV; keep a consistent taxonomy when adding administrations.

## Repository

Repository: `mswhitby/uil-tracker`. Commit only source files and documentation. Never commit student CSVs, answer sheets or private answer keys. A static site can run on a school-approved host if desired, but local use is simplest and no deployment is required. Public hosting does not authenticate users; the app code alone contains no student data. Do not embed CSV files in a hosted version. No Playground code or repository changes are needed.
