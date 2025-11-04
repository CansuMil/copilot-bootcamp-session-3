# Product Requirements Document (PRD) - Todo App Upgrade

## 1. Overview

We are upgrading the basic Todo app to support due dates, priorities, and task filters. The goal is to make the app more practical for users to organize and prioritize tasks, while keeping the design simple and teachable. All enhancements will use local storage only, with no backend changes.

---

## 2. MVP Scope

- Add a due date field to each task (optional, ISO format YYYY-MM-DD)
- Add a priority field: enum with values P1, P2, P3 (default is P3)
- Filters: All, Today, Overdue
- Store all data locally (no backend or external storage)
- Data model validation:
  - title: required
  - priority: "P1" | "P2" | "P3", default "P3"
  - dueDate: optional, invalid values ignored

---

## 3. Post-MVP Scope

- Visually highlight overdue tasks (e.g., red highlight)
- Sorting order for tasks:
  1. Overdue first
  2. By priority (P1 → P3)
  3. By due date (ascending)
  4. Tasks without a due date last

---

## 4. Out of Scope

- Notifications
- Recurring tasks
- Multi-user support
- Keyboard navigation
- External storage
