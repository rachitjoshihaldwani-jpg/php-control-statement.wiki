# INTRODUCTION

[Control statements in PHP](https://www.tpointtech.com/control-statements-in-php) are used to control the flow of a program. They help a program decide which statements should be executed and how many times they should run.

For example, a program may need to execute some code only when a condition is true, or repeat a block of code several times. PHP provides different control statements for these situations.

Types of Control Statements in PHP

The commonly used control statements in PHP are:

if

if-else

if-elseif-else

switch

for

while

do-while

foreach

break

continue

**1. If Statement**

The if statement executes a block of code when a given condition is true.

<?php
$age = 20;

if ($age >= 18) {
    echo "You are eligible.";
}
?>

Here, the message is displayed because the condition is true.

**2. If-Else Statement**

The if-else statement provides two possible paths. If the condition is true, the if block runs; otherwise, the else block runs.

<?php
$number = 10;

if ($number > 0) {
    echo "Positive number";
} else {
    echo "Negative number";
}
?>

**3. If-Elseif-Else Statement**

When there are multiple conditions, elseif can be used.

<?php
$marks = 75;

if ($marks >= 80) {
    echo "Grade A";
} elseif ($marks >= 60) {
    echo "Grade B";
} else {
    echo "Grade C";
}
?>

**4. Switch Statement**

The switch statement is useful when a variable needs to be compared with several possible values.

<?php
$day = 2;

switch ($day) {
    case 1:
        echo "Monday";
        break;
    case 2:
        echo "Tuesday";
        break;
    case 3:
        echo "Wednesday";
        break;
    default:
        echo "Invalid day";
}
?>

**5. For Loop**

A for loop is used when you know how many times a block of code should execute.

<?php
for ($i = 1; $i <= 5; $i++) {
    echo $i . "<br>";
}
?>

This displays numbers from 1 to 5.

**6. While Loop**

The while loop executes a block of code as long as its condition remains true.

<?php
$i = 1;

while ($i <= 5) {
    echo $i . "<br>";
    $i++;
}
?>

**7. Do-While Loop**

The do-while loop executes the code at least once before checking the condition.

<?php
$i = 1;

do {
    echo $i . "<br>";
    $i++;
} while ($i <= 5);
?>

**8. Foreach Loop**

The foreach loop is commonly used to access each element of an array.

<?php
$colors = ["Red", "Green", "Blue"];

foreach ($colors as $color) {
    echo $color . "<br>";
}
?>

**9. Break Statement**

The break statement stops a loop or switch statement immediately.

<?php
for ($i = 1; $i <= 5; $i++) {
    if ($i == 3) {
        break;
    }
    echo $i . "<br>";
}
?>

**10. Continue Statement**

The continue statement skips the current iteration and moves to the next iteration of the loop.

<?php
for ($i = 1; $i <= 5; $i++) {
    if ($i == 3) {
        continue;
    }
    echo $i . "<br>";
}
?>

In this example, 3 is skipped.

**Conclusion**

Control statements are an important part of PHP programming. They allow developers to make decisions, repeat operations, skip iterations, and control the execution of a program. Understanding if, switch, loops, break, and continue makes it easier to write clear and useful PHP programs.