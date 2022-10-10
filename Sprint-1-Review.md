# **Product Vision:**

The vision behind our project is to create a user friendly, interactive website that educates on and makes correct conversions of Euler Angles to quaternions. The goal is to provide information to users who want to better understand Euler angles and the use of quaternions in 3D rotation, as well as information about the conversion methods, specifically when the conversion of a quaternion to Euler angles is unable to return the expected values. 

Euler angles are three angles that describe the rotation of an object with respect to a fixed coordinate system. Because the three angles can be applied in different orders, resulting in different rotations, Euler angles are represented by twelve different rotation sequences. While Euler Angles are incredibly useful for understanding an objects orientation, there are limitations to using them based on a phenomenon know as Gimbal Lock, which is where quaternions become very useful. The quaternion number system is a 4D extension of the complex number system, consisting of a scalar and a vector component. Though difficult to fully understand how it works, the quaternion number system has become a great tool when describing orientation in 3d space. Therefore it is useful for Euler Angles to be converted to quaternions using one of twelve methods based on the rotation sequence of the angles. 

Unfortunately, there are some issues with the conversion methods from quaternions to Euler angles in addition to a lack of information on the internet regarding all twelve of the conversion methods. Since the methods use trigonometric functions, specifically arcsin, arctan, and arccos, there is a limited range of values that can be returned from these methods, meaning that when Euler angles are converted into a quaternion, it may not be possible to get these same angles back out from the conversion of quaternion to Euler angles. Therefore, this website will seek not only to make the correct conversions for users, but also provide information regarding the range of values that each method is able to return and show how the methods work at a deeper level. 

Some other goals for this website include giving information concerning the mathematics behind Euler angles, rotation matrices, and quaternions, providing an interactive graph showing various rotations of an object and the corresponding quaternions, and recommending additional resources to users for more information.

# **Hardware:**
- Computer

# **Software:**
- **Code:** Python, Mathematica?
- **Website Builder:** Flask (Python Web Framework)
- **Server Provider:** GitHub 
- **Team Communication:** Discord
- **Code Editor:** Visual Studio Code

# **Product Backlog:**

# **Sprint 1 Goals:**

- Create an outline for our website and decide what pages it will have

- Research and pull together the 12 mathematical methods for the conversion of Euler angles to a quaternion, and a quaternion to Euler angles.

- Look at how different languages implement trig functions and find the best language for implementing the twelve methods. Then begin implementing these methods.

- Debug and review Keely's previously implemented methods for errors or flaws, and begin finding the ranges of values that can be returned from the quaternion to Euler methods. 

- Organize GitHub and add information on the Wiki specifically regarding the Sprint 1 Review.

- Work on the Architecture Diagram


# **Sprint 1 Backlog:**




