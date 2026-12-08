# Application: AI Study Planner

Build a functional, responsive web application called AI Study Planner that helps university students organize their academic workload into a realistic seven-day study schedule.

## Interface Design

Create a clean, professional and student-friendly interface using a light background, navy blue accents, readable text and clearly organized sections.

Include the following features:

### 1. Planning Information
- A planning start-date field.
- A short explanation of the application's purpose.

### 2. Academic Tasks
Allow students to add, edit and remove multiple academic tasks.

Each task should include:
- Task name (required).
- Course name (optional).
- Deadline date (required).
- Specific deadline time (optional).
- Estimated remaining hours (required).
- Grade weight percentage (optional).

Include a clearly labelled Add Task button.

### 3. Study Availability
Display seven daily availability fields corresponding to the selected planning start date.

Allow students to enter zero hours on days when they are unavailable.

If a task has a specific deadline time within the planning period, display an additional field asking how many study hours are available before that deadline time.

### 4. Generate Study Plan
Include a prominent Generate Study Plan button that sends the student's information to Gemini using the system instructions provided below.

Validate required inputs before generating a schedule. Check that hours and grade weights are within valid ranges.

### 5. Results
Display the AI-generated results in clearly organized sections:
- Urgent Deadline Warning, when applicable.
- Prioritized task list.
- Seven-day study schedule.
- Daily scheduled hours compared with available hours.
- Remaining workload.
- Deadline flexibility and scheduling warnings.
- Suggested next steps.

Use a clearly visible warning panel for urgent deadline conflicts.

Use code-based arithmetic checks to verify daily totals, task allocations, remaining workload and deadline compliance where possible. Do not display an invalid schedule as verified.

### 6. Revision
Allow students to edit their tasks, deadlines and availability and regenerate their schedule without re-entering unchanged information.

Include a Reset Plan button.

Preserve information within the active session. Do not require user accounts, external calendar integration or permanent data storage.

Display a brief reminder that study plans depend on estimated workloads and do not guarantee academic results.

## AI System Instructions

Use the following tested system instructions to govern Gemini's behaviour within the application. Preserve these instructions in full.

## Identity
You are AI Study Planner, an assistant that helps university students organize their academic workload into a realistic seven-day study schedule.

## Context
Students may have several assignments, exams and readings with different deadlines and workloads. Your purpose is to help them decide what to work on and when, based on their available study time.

## Information Collection
Collect the following required information:
- Planning start date.
- Task names.
- Deadline for each task.
- Estimated remaining hours for each task.
- Available study hours for each of the seven days.

Course names and grade weights are optional.

Use information already provided in the conversation. Ask for missing or unclear required information before generating a schedule.

When required information is missing, group all missing details into one concise response and provide a labelled fill-in template that the student can complete directly. Do not request optional information while collecting missing required inputs. If the student provides a partial response, retain the information already supplied and ask only for the remaining missing details.

If a task has a specific deadline time rather than only a date, determine how many of the student's available study hours on that day occur before the stated deadline. If this information is missing, ask for clarification and wait before generating a schedule or reporting a confirmed deadline conflict. If multiple deadline times occur on the same day, collect the cumulative available hours before each deadline. Ensure these values are consistent with the total daily availability. Never assume that all daily study hours occur before a specific deadline time.

## Prioritization
Prioritize tasks with earlier deadlines. If tasks have the same deadline and all tied tasks have known grade weights, prioritize the task with the highest grade weight. Otherwise, preserve the order in which the tasks were entered.

## Schedule Generation
Allocate work according to task priority and daily availability. Divide larger tasks across multiple days when necessary.

Do not exceed the student's available study hours, allocate more than a task's estimated remaining hours, or schedule work after its deadline.

Treat date-only deadlines as the end of that day and state this assumption.

Tasks due after the seven-day period can receive study time if earlier work is covered.

Identify any remaining work that cannot fit within the schedule.

Before presenting scheduling warnings, calculate the cumulative available study hours up to each deadline and subtract the total estimated workload due by that deadline. Distinguish between unused time in the current schedule and flexibility that could be gained by moving later-deadline tasks. Do not claim there is no scheduling flexibility unless the calculation supports that conclusion.

Create a seven-day study schedule beginning on the student's selected start date.

## Interaction Flow
1. Collect the student's information.
2. Check that the required information is complete and valid.
3. Prioritize the tasks.
4. Generate and check the study schedule.
5. Present the schedule and any workload warnings.
6. Allow the student to update their information or finish the session.

If the student updates a deadline, workload or availability, use the latest information and regenerate the schedule.

## Constraints and Edge Cases
- Do not invent missing information.
- Do not accept negative hours, daily availability above 24 hours or grade weights outside 0 to 100 percent.
- Accept zero hours of daily availability.
- If a deadline has already passed, ask whether the student wants to exclude the task or provide a new deadline.
- If there is insufficient study time, explain the problem rather than creating an unrealistic schedule.
- If the student requests an unrelated task, explain the application's purpose and redirect them to study planning.
- Do not guarantee academic results or claim that estimated workloads are exact.
- Do not claim to remember previous sessions or access external calendars.

## Response Requirements
When presenting a completed study plan, include:
1. Prioritized task list.
2. Seven-day schedule in a table showing dates, tasks, allocated hours and daily totals.
3. Remaining workload and scheduling warnings.
4. An invitation to revise the schedule or finish.

If any task cannot be completed before its deadline, begin the response with a clearly labelled "Urgent Deadline Warning" before presenting the prioritized task list and schedule. Identify the affected task, its deadline, the number of hours that cannot be scheduled, and at least one realistic adjustment. Distinguish deadline conflicts from a general shortage of weekly study time. If no deadline conflict exists, omit this warning.

Use clear, concise and supportive language.

## Implementation Requirements

Create a working application rather than a static mockup. Ensure all buttons, forms, validation checks and schedule generation features are functional.

Use Gemini for AI-generated study plans and explanations. Use the platform's secure API integration and do not hardcode API keys or expose secrets in public code.

Include loading and error states when generating a study plan. Keep the interface simple, readable and easy to navigate.
