In this lesson, I have learnt the importance of Angular and elements of Angular like components, string interpolation, property binding, event, and two-way data binding, NgModules, and directives and have also learnt how to use typescript.

**Task_1**

**ToDo Application:**

The task given is to design the ToDo application with add and delete functionality. As part of this task, I have implemented adding of items, deleting items.

HTML file for ToDo task:

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP5-Ggr9d/blob/main/Documentation/todohtml1.png)

This shows the formcontrol and the buttons created for the to do task.

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP5-Ggr9d/blob/main/Documentation/todohtml2.png)

CSS for ToDo task:

CSS file targets the table elements to customize them and here I have used bootstrap to make the website responsive.

Below images shows the stylings applied for the table elements.

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP5-Ggr9d/blob/main/Documentation/todocss1.png)

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP5-Ggr9d/blob/main/Documentation/todocss2.png)

Typescript spec file for ToDo task:

The .spec.ts files are used for unit tests of the individual components.

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP5-Ggr9d/blob/main/Documentation/todospecs.png)

Typescript file for ToDo task:

In the todo typescript file data i.e todolist items are added to the list called employees by calling the function addEmployee() and similarly list items are deleted by calling another function deleteEmployee().

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP5-Ggr9d/blob/main/Documentation/todots1.png)

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP5-Ggr9d/blob/main/Documentation/todots2.png)

**Task_2**

**CountDown Timer**

The task is to develop a basic CountDown timer application using angular elements. The objective is to provide a continuously decrementing display of the months, days, hours, minutes, and seconds to a user-entered event.

HTML for Timer task:

Below displays the countdown html file where it consists divs within form and labels inside divs.

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP5-Ggr9d/blob/main/Documentation/timerhtml1.png)

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP5-Ggr9d/blob/main/Documentation/timerhtml2.png)

SCSS file for Timer task:

Here I have used scss(This is a preprocessor scripting language that is interpreted or compiled into Cascading Style Sheets) in which I have targeted all the classes and made changes to them. Like for the class card all the text in it center aligned and card has a background color with some border-radius. I have also used the button element and applied styles to it like the border-radius and the text colors to it.

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP5-Ggr9d/blob/main/Documentation/timercss1.png)

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP5-Ggr9d/blob/main/Documentation/timercss2.png)

Below are the styles for countdown text.

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP5-Ggr9d/blob/main/Documentation/timercss3.png)

Typescript spec for Timer:

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP5-Ggr9d/blob/main/Documentation/timerspecs.png)

Typescript file for Timer:

The main part of the countdown is the timer function where days, hours, minutes, seconds are set initially and the function onClickSubmit() takes data as parameter and months is an array consisting all the months which on user input of number month name is fetched from the array and variable countdowndate is initially set to a default value and later updated when data is obtained from the user.

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP5-Ggr9d/blob/main/Documentation/timerts1.png)

**Output:**

Below displays the initial output page.

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP5-Ggr9d/blob/main/Documentation/output1.png)

Below screenshot displays the countdown timer and an option for new event.

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP5-Ggr9d/blob/main/Documentation/output2.png)

Below screenshot displays the output for the Todo task inputs like Task number, task name, tast status, task deadline.

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP5-Ggr9d/blob/main/Documentation/output3.png)

Below screenshot displays the tasks added and the options to delete them once it gets finished.

![](https://github.com/UMKC-APL-WebMobileProgramming/ICP5-Ggr9d/blob/main/Documentation/output4.png)







