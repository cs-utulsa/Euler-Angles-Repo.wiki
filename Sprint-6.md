# **Product Vision:**

The vision behind our project is to create a user-friendly, interactive web app that educates on and makes correct conversions of Euler Angles to quaternions. The goal is to provide information to users who want to better understand Euler angles and the use of quaternions in 3D rotation, as well as information about the conversion methods, specifically when the conversion of a quaternion to Euler angles is unable to return the expected values. 

Euler angles are three angles that describe the rotation of an object concerning a fixed coordinate system. Because the three angles can be applied in different orders, resulting in different rotations, Euler angles are represented by twelve rotation sequences. While Euler Angles are incredibly useful for understanding the orientation of an object, there are limitations to using them based on a phenomenon known as Gimbal Lock, which is where quaternions become very useful. The quaternion number system is a 4D extension of the complex number system, consisting of a scalar and a vector component. Though difficult to fully understand how it works, the quaternion number system has become a great tool when describing orientation in 3d space. Therefore it is useful for Euler Angles to be converted to quaternions using one of twelve methods based on the rotation sequence of the angles. 

Unfortunately, there are some issues with the conversion methods from quaternions to Euler angles in addition to a lack of information on the internet regarding all twelve of the conversion methods. Since the methods use trigonometric functions, specifically arcsin, arctan, and arccos, there is a limited range of values that can be returned from these methods, meaning that when Euler angles are converted into a quaternion, it may not be possible to get these same angles back out from the conversion of quaternion to Euler angles. Therefore, this web application will seek not only to make the correct conversions for users but also to provide information regarding the range of values that each method is able to return and show how the methods work at a deeper level. 

Some other goals for this project include giving information concerning the mathematics behind Euler angles, rotation matrices, and quaternions, providing an interactive graph showing various rotations of an object and the corresponding quaternions, and recommending additional resources to users for more information.

# **Hardware:**
- Computer

# **Software:**
- **Code:** Python, JavaScript, LaTeX, HTML, CSS
- **Microframeworks:** Flask (Python Web Framework), JupyterHub, Bootstrap
- **Server Provider:** AWS 
- **Team Communication:** Discord, GroupMe
- **Code Editor:** Visual Studio Code

# **Product Backlog:**
This is a list of our user stories and their corresponding acceptance criteria, with many divided between what we consider to be a novice or an expert user. We gave a rating for the estimated effort for each task on a scale from 1 to 10, with 10 taking the most effort. A novice user has just entered the world of 3D rotation and is looking for a deeper understanding, while an expert user is well versed in conversions, possibly in a corporate setting.

* As a general user, I want to be able to input an Euler angle and see the output of the corresponding quaternion, and vice versa.
    * Given I need to perform a transformation and I input the appropriate values, I will receive the proper and accurate result.
    * Estimated time: 30 hours
    * Estimated effort: 10
* As a novice user, I want to receive an explanation of the various rotations of the Euler angles to gain understanding.
    * Given I do not understand a type of rotation, I will be able to click a button and receive an explanation.
    * Estimated time: 3 hours
    * Estimated effort: 3
* As a novice user, I want the output to update as the various inputs change so I can see incremental differences.
    * Given I want to change the coordinate or rotation of an angle, and I input a new value, I will receive a new result instantly.
    * Estimated time: 5 hours
    * Estimated effort: 4
* As a novice user, I want to see a graph that is aligned with my input to fully visualize the conversion.
    * Given that I want to convert a set of Euler angles to a quaternion and that I input correct values, an image on a graph representing the converted angle will be available for me to view.
    * Estimated time: 20 hours
    * Estimated effort: 8
* As a novice user, I want to know when conversion back to Euler may produce a different result than expected so I will not be confused.
    * Given I input an Euler angle whose domain causes an issue with the trigonometric functions, I will receive a warning indicating that the resulting Quaternion will possibly correspond to a different set of Euler angles upon conversion.
    * Estimated time: 10 hours
    * Estimated effort: 6
* As a novice user, I want guidance so I do not get stuck on issues in interpretation.
    * Given I am confused, and I click on a link to help documentation, I will be directed to a page that describes the processes in an easy-to-understand way.
    * Estimated time: 5 hours
    * Estimated effort: 3
* As an expert user, I want a clean, modern interface for conversions that is not bloated with unnecessary, extra information.
    * Given I want to convert an Euler or quaternion angle and visit this web application, I will be able to make these conversions quickly on a user-friendly, clean interface.
    * Estimated time: 20 hours
    * Estimated effort: 8
* As a novice user, I want to be able to interact with a graph and move it around to better understand the values I input. 
    * Given I want to interact with a graph, I will be able to input my values and then move the graph around using my cursor.
    * Estimated time: 30 hours
    * Estimated effort: 10
* As a general user, I want to learn more about quaternions and 3D rotations easily without spending hours researching them.
    * Given I want to learn more about quaternions and 3D rotations easily, I will be able to click a button that directs me to a learning center with little write-ups about these topics. 
    * Estimated time: 12 hours
    * Estimated effort: 6
* As a novice user, I want to access additional resources about quaternions and 3D rotations without having to search for them on the internet.
    * Given I want to access additional resources, I will be able to click a button that directs me to a page where all additional resources are displayed, and a search bar allows me to narrow them down. 
    * Estimated time: 8 hours
    * Estimated effort: 5
* As a novice user, I would like to learn more about linear algebra and the concepts that make these conversions possible at a more fundamental level so that when I read about 3D rotation, I can better understand it. 
    * Given, I would like to learn more about linear algebra and the fundamental concepts behind these conversions, I will be able to easily access lessons that dive into linear algebra topics.
    * Estimated time: 15 hours
    * Estimated effort: 7
* As a general user, I would like to know how Convert+ can be used in a practical way and why the converter is important with its various types of conversions.
    * Given, I would like to know how Convert+ can be used in a practical way and why the converter is important, I will be able to read about its uses and practicality in specific industries and fields of study on the home page. 
    * Estimated time: 3 hours
    * Estimated effort: 3
* As a general user, I would like to access a calculator to perform matrix operations and the operations talked about in the lessons.
    * Given, I would like to access a calculator to perform additional operations linked to the lessons, I will be able to find a link in the lessons to a related calculator or access it through a calculator landing page. 
    * Estimates time: 25 hours
    * Estimated effort: 9

# **Sprint 6 Goals:**
* Complete the quaternion to Euler angle converter implementation
    * Create a rotation model that displays the conversions
* Scale website to fit different screens
* Additional converters
    * Determinant calculator, inverse operator, transpose operator
         * Map new matrix operation calculators to the lessons for greater interaction 
    * Derivative calculator
    * Triangle solver
* New test cases
    * Individual test cases
    * Integration test cases
* Fix broken links

# **Sprint 6 Backlog:**
* As a novice user, I want to see a graph that is aligned with my input to fully visualize the conversion.
    * Configure form boxes and create a user friendly rotation model for quaternion to Euler angles converter
* As a general user, I would like to access a calculator to perform matrix operations and the operations talked about in the lessons.
    * Add in additional converters for linear algebra concepts
* As a novice user, I want to access additional resources about quaternions and 3D rotations without having to search for them on the internet.
    * Fix the links to the additional resources and make sure that the titles match the content of the link. 
* As a general user, I want to be able to input an Euler angle and see the output of the corresponding quaternion, and vice versa.
    * Finish implementation of quaternion to Euler angles converter
* As a novice user, I would like to learn more about linear algebra and the concepts that make these conversions possible at a more fundamental level so that when I read about 3D rotation, I can better understand it. 
    * Make the lessons more interactive by implementing the matrix operation calculators within them.


**General Assignments and Priorities:**
The focus for this sprint has been on the addition of new converters and calculators as well as the completion of the quaternion to Euler angles converter. We had a lot of new ideas coming into Sprint 6 about ways to expand our website and reach a wider range of users through the implementation of matrix operation calculators, a derivative calculator, and a triangle solver. The matrix operation calculators can make the lessons more interactive for the users since they will be able to access them as they read about the specific operations. 

We were able to complete the implementation of a determinant calculator and plan to add in one for multiplication, the inverse, and the transpose. The triangle solver was also implemented successfully as well as the derivative calculator. Beyond the addition of these calculators, we worked to fix up a few flaws we saw in our website specifically with some broken links.

**Individual Tasks:**

Keely: During this sprint I focused on the backend side of the determinant calculator. I spent some time researching and learning more about HTML and javascript, specifically how to change HTML dynamically. For the backend of the determinant function, I had to make sure I was collecting the values correctly from the pop up window and creating the matrix accurately from these values using math.js. Once we finished the calculator, I attached it to the bottom of the determinant lesson so that users can have it accessible upon learning about it. 

Issa: In this sprint, I started working by searching for what converters we can add to the site. I was excited about adding a derivative calculator with our nice interface and mobile capability as there aren't many options that offer to calculate a derivative. On the front end I started by creating a page with Latex input to show the mathematical syntax then later replaced it with Katex for better support. when working on the backend I found out that Maxima the service developed by MIT and uses Lisp language to do the calculation does not have an API and we must install the software on a machine but there is no documentation on how to integrate the machine and the JS code. Aside from that, AWS started notifying us about reaching %85 of our free computing so I paused. Next, I created a Triangle Values calculator that accepts the Coordinates of Vertices and outputs the measurements of the sides, angles, area, and perimeter. To do that I coded mathematical formulas using JavaScript and tested the calculator to check the output values, that it does not accept wrong input types, and it has initial values.

Yao: In this sprint, my primary task was to refine the front-end code, such as fixing the issue with the "Contact Us" page where users couldn't input information and linking all the pages together. I also spent some time searching for new features to add to the website. I added a trigonometric function converter, where users can input an angle and see its corresponding trigonometric functions in a Cartesian coordinate system. With the help of some open-source websites, I wrote a JavaScript code to visualize the trigonometric functions. When users first enter this page, they can see an animation of a Cartesian coordinate system. Then, when they input an angle, they can see its various sides displayed in different colors in the image in real-time. However, the UI of this page still needs some refinement.


# **Test Cases:**

Keely: 

Test 1:
* Purpose: To test the accuracy of the determinant calculator based on input values for the matrix that should return the determinant value of zero.
* Setup: Navigate to the determinant calculator from the Converters Home page. Input the value 3 into the text box to give the matrix 3 rows and columns.
* Inputs: 

![Screen Shot 2023-03-30 at 9 47 36 AM](https://user-images.githubusercontent.com/112358628/228874858-2926cf50-c594-459d-8410-33331d2e4b4a.png)

Test 2:
* Purpose: To test the accuracy of the determinant calculator based on input values for the matrix that should return a determinant value less than zero.
* Setup: Navigate to the determinant calculator from the Converters Home page. Input the value 3 into the text box to give the matrix 3 rows and columns.
* Inputs: 

![Screen Shot 2023-03-30 at 10 19 41 AM](https://user-images.githubusercontent.com/112358628/228884372-5651be3c-0659-4fa5-8876-97d31c34004a.png)

Test 3: 
* Purpose: To test the accuracy of the determinant calculator based on input values for the matrix that should return a determinant value greater than zero.
* Setup: Navigate to the determinant calculator from the Converters Home page. Input the value 3 into the text box to give the matrix 3 rows and columns.
* Inputs: 

![Screen Shot 2023-03-30 at 10 20 22 AM](https://user-images.githubusercontent.com/112358628/228884560-59d4ad78-7775-4953-a5b6-bd7836365bae.png)

Coverage: 
* Tests for determinant calculator accuracy:
    * Matrix size 2: Test inputs for determinant equal to, greater than, and less than zero
    * Matrix size between 3 and 9 inclusive: Test inputs for determinant equal to, greater than, and less than zero
    * Matrix size 10: Test inputs for determinant equal to, greater than, and less than zero
* Coverage of Tests 1-3: 3/9 = 33.3%

