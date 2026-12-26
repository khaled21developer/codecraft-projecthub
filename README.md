# CodeCraft ProjectHub

A bilingual (Arabic / English) work-management platform for projects, teams and meetings. Decisions made in a meeting become tracked tasks, so nothing agreed on gets lost.

![CodeCraft ProjectHub](images/cover.png)

## Features

- **Projects and tasks:** owners, members, priorities, deadlines and progress
- **Meetings:** agenda, participants, minutes and decisions (in person, online or hybrid)
- **Decisions to tasks:** turn a meeting decision into a project task in one click
- **Invitations:** email invitations, plus an `.ics` calendar file for Outlook and Google Calendar
- **Access control:** only project members can open a project, and only its owner can edit or delete it
- **Arabic and English:** full right-to-left and left-to-right layouts, on desktop and mobile

## Screenshots

All names and figures are demo data.

| Dashboard | Project |
|---|---|
| ![Dashboard](images/en_dashboard.png) | ![Project page](images/en_project.png) |
| **Meeting, minutes and decisions** | **Arabic dashboard** |
| ![Meeting page](images/en_meeting.png) | ![Arabic dashboard](images/ar_dashboard.png) |
| **Projects (Arabic)** | **My tasks (Arabic)** |
| ![Projects in Arabic](images/ar_projects.png) | ![My tasks in Arabic](images/ar_mytasks.png) |

## How it is built

- **Stack:** Python, Django, PostgreSQL, Bootstrap, Docker Compose, Nginx, Gunicorn
- **Structure:** separate Django apps for accounts, projects and meetings, with middleware for switching language
- **Tests:** 23 automated tests cover permissions, project and task flows, meetings, calendar export and language switching

## بالعربية

<div dir="rtl">

منصة عربية وإنجليزية لإدارة المشاريع والفرق والاجتماعات. كل قرار في الاجتماع يتحول إلى مهمة لها مسؤول وموعد. الكود خاص وغير منشور هنا.

للحصول على عرض تجريبي أو رخصة استخدام: واتساب <span dir="ltr">+972592416760</span> أو khalidrhamad@gmail.com

</div>

## Source code and licensing

This page presents the product. The source code is private and is not published here.

- **Employers:** I can walk you through the code in a call or give read access on request.
- **Clients:** contact me for a demo or a licence.

**Khaled Hammad**, founder of CodeCraft (Gaza, Palestine)

khalidrhamad@gmail.com · WhatsApp +972592416760 · [LinkedIn](https://www.linkedin.com/in/khaled-hammad-90b34425b) · [GitHub](https://github.com/khaled21developer)

© 2026 CodeCraft. All rights reserved. The text and images on this page may not be reused without permission.
