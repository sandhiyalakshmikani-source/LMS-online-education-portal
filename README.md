# LearnSphere – Learning Management System (LMS)

A frontend-only LMS project built for the assignment using HTML5, CSS3, JavaScript and Bootstrap 5.

## Features
- 12 required pages: Home, Login, Registration, Dashboard, Course Management, My Learning, Study Materials, Online Quiz, Assignment Management, Progress Tracking, Announcements and Certificate.
- Responsive Bootstrap layout and shared navigation.
- JavaScript form validation.
- Sample course enrollment, learning progress, quiz scoring and assignment status.
- Browser localStorage stores demo student name, enrollments, progress, quiz score and assignment status.
- Sample downloadable study notes.
- Print-friendly certificate.

## Run the project
1. Extract the ZIP file.
2. Open the folder in Visual Studio Code.
3. Open `index.html` in a browser, or use the VS Code Live Server extension.
4. For demo login use:
   - Email: `student@example.com`
   - Password: `learn123`
5. You can also register a sample student. Data is stored only in the current browser.

## Project structure
```
LMS_Online_Education_Portal/
├── index.html
├── login.html
├── register.html
├── dashboard.html
├── courses.html
├── learning.html
├── materials.html
├── quiz.html
├── assignments.html
├── progress.html
├── announcements.html
├── certificate.html
├── css/style.css
├── js/app.js
└── materials/
    ├── html-css-notes.txt
    ├── javascript-notes.txt
    └── python-notes.txt
```

## Important demo note
This is a frontend demonstration only. Login is not connected to a real authentication server. Course, quiz and assignment data are sample data. Bootstrap is loaded from a CDN, so an internet connection is needed for Bootstrap styling and responsive components.
