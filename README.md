<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>My Portfolio</title>
  <style>
    body {
      background-color: #f0f8ff;
      font-family: 'Verdana', sans-serif;
    }
    header {
      text-align: center;
      color: #333;
    }
    header img {
      width: 150px;
      border-radius: 50%;
      transition: transform 0.3s;
    }
    header img:hover {
      transform: scale(1.1);
    }
    .about, .skills {
      margin: 20px auto;
      max-width: 600px;
      padding: 20px;
      background: white;
      box-shadow: 0 2px 8px rgba(0,0,0,0.1);
    }
    .skills ul {
      list-style-type: none;
      padding: 0;
    }
    .skills li {
      display: inline-block;
      background: #add8e6;
      margin: 5px;
      padding: 8px 15px;
      border-radius: 8px;
      transition: background 0.3s;
    }
    .skills li:hover {
      background: #6495ed;
      color: white;
    }
  </style>
</head>
<body>
  <header>
    <img src="profile.jpg" alt="Profile Picture">
    <h1>Your Name</h1>
  </header>
  <section class="about">
    <h2>About Me</h2>
    <p>This is a brief bio about yourself.</p>
  </section>
  <section class="skills">
    <h2>Skills</h2>
    <ul>
      <li>HTML5</li>
      <li>CSS3</li>
      <li>JavaScript</li>
    </ul>
  </section>
</body>
</html>
