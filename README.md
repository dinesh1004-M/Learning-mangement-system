# Learning-mangement-system
A full-stack Learning Management System (LMS) for managing courses, students, instructors, assignments, and progress tracking.
<!DOCTYPE html>
<html>
<head>
    <title>Learning Management System</title>
    <style>
        body{
            font-family: Arial;
            margin:20px;
            background:#f4f4f4;
        }

        .container{
            max-width:900px;
            margin:auto;
            background:white;
            padding:20px;
            border-radius:10px;
        }

        input,select{
            width:100%;
            padding:10px;
            margin:10px 0;
        }

        button{
            padding:10px 15px;
            background:#007bff;
            color:white;
            border:none;
            cursor:pointer;
        }

        table{
            width:100%;
            border-collapse:collapse;
            margin-top:20px;
        }

        th,td{
            border:1px solid #ddd;
            padding:10px;
        }

        th{
            background:#007bff;
            color:white;
        }
    </style>
</head>

<body>

<div class="container">

<h1>Learning Management System</h1>

<h3>Add Course</h3>

<input type="text" id="courseName" placeholder="Course Name">

<input type="text" id="instructor" placeholder="Instructor Name">

<button onclick="addCourse()">Add Course</button>

<h3>Enroll Student</h3>

<input type="text" id="studentName" placeholder="Student Name">

<select id="courseSelect"></select>

<button onclick="enrollStudent()">Enroll</button>

<h3>Courses</h3>

<table>
<thead>
<tr>
<th>Course</th>
<th>Instructor</th>
<th>Students</th>
</tr>
</thead>

<tbody id="courseTable">
</tbody>
</table>

</div>

<script>

let courses = [];

function addCourse(){

    const courseName =
    document.getElementById("courseName").value;

    const instructor =
    document.getElementById("instructor").value;

    if(courseName==="" || instructor===""){
        alert("Fill all fields");
        return;
    }

    courses.push({
        courseName,
        instructor,
        students:[]
    });

    document.getElementById("courseName").value="";
    document.getElementById("instructor").value="";

    updateCourses();
}

function enrollStudent(){

    const student =
    document.getElementById("studentName").value;

    const index =
    document.getElementById("courseSelect").value;

    if(student===""){
        alert("Enter student name");
        return;
    }

    courses[index].students.push(student);

    document.getElementById("studentName").value="";

    updateCourses();
}

function updateCourses(){

    const table =
    document.getElementById("courseTable");

    const select =
    document.getElementById("courseSelect");

    table.innerHTML="";
    select.innerHTML="";

    courses.forEach((course,index)=>{

        select.innerHTML += `
        <option value="${index}">
        ${course.courseName}
        </option>`;

        table.innerHTML += `
        <tr>
        <td>${course.courseName}</td>
        <td>${course.instructor}</td>
        <td>${course.students.join(", ")}</td>
        </tr>`;
    });
}

</script>

</body>
</html>
