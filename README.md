<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Professor & Student Pages - README</title>
    <style>
        body {
            font-family: Arial, Helvetica, sans-serif;
            line-height: 1.6;
            margin: 40px;
            background-color: #f9f9f9;
            color: #333;
        }
        h1, h2, h3 {
            color: #2c3e50;
        }
        code, pre {
            background: #eee;
            padding: 10px;
            display: block;
            overflow-x: auto;
            border-radius: 5px;
        }
        ul {
            margin-left: 20px;
        }
        .section {
            background: #ffffff;
            padding: 20px;
            margin-bottom: 20px;
            border-radius: 8px;
            box-shadow: 0 0 5px rgba(0,0,0,0.05);
        }
    </style>
</head>
<body>

<h1>Professor & Student Pages Web Project</h1>

<div class="section">
    <h2>Overview</h2>
    <p>
        This project is a web-based academic system designed to support interaction
        between students and professors. It provides separate pages and functionalities
        for managing subjects, MCQs, progress tracking, results, and user profiles.
    </p>
</div>

<div class="section">
    <h2>Features</h2>

    <h3>Student Features</h3>
    <ul>
        <li>Student dashboard</li>
        <li>View subjects</li>
        <li>Answer MCQs</li>
        <li>View results and recommendations</li>
        <li>Track academic progress</li>
        <li>Manage profile and settings</li>
    </ul>

    <h3>Professor / Admin Features</h3>
    <ul>
        <li>Manage subjects</li>
        <li>Create and manage MCQs</li>
        <li>Manage questions</li>
        <li>View student results</li>
    </ul>
</div>

<div class="section">
    <h2>Project Structure</h2>
    <pre>
professor-student-pages/
│
├── css/
│   ├── style.css
│   ├── Main-style.css
│   ├── MCQs-Mang.css
│   ├── ques-style.css
│   └── result-style.css
│
├── js/
│   ├── main.js
│   ├── subjects.js
│   └── result.js
│
├── Avatars/
│
├── login.html
├── signup.html
├── reset-password.html
├── Main-stu.html
├── progress.html
├── progressdetails.html
├── subject.html
├── subjectmang.html
├── MCQ-Mang.html
├── Questions.html
├── result.html
├── recommendation.html
├── setting.html
├── setting-stu.html
├── about.html
├── contact.html
└── 404.html
    </pre>
</div>

<div class="section">
    <h2>Technologies Used</h2>
    <ul>
        <li>HTML5</li>
        <li>CSS3</li>
        <li>JavaScript (Vanilla)</li>
    </ul>
</div>

<div class="section">
    <h2>How to Run the Project</h2>
    <ol>
        <li>Download or clone the project folder.</li>
        <li>Open the project in any code editor.</li>
        <li>Open <strong>login.html</strong> in a web browser.</li>
        <li>Navigate through the pages using the interface.</li>
    </ol>
    <p>No backend or server setup is required.</p>
</div>

<div class="section">
    <h2>Future Improvements</h2>
    <ul>
        <li>Backend integration (Firebase or database)</li>
        <li>User authentication and roles</li>
        <li>Real-time progress tracking</li>
        <li>Improved UI/UX design</li>
    </ul>
</div>

<div class="section">
    <h2>Notes</h2>
    <p>
        This project is intended for educational purposes.
        All data is currently static and handled on the client side.
    </p>
</div>

<div class="section">
    <h2>Author</h2>
    <p>
        Developed as part of an Information Technology academic project.
    </p>
</div>

</body>
</html>
