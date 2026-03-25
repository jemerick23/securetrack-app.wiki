# Module 2 – Android Setup & Innovation

## Understanding Innovation in Android App Development

Mobile applications are designed to solve real-world problems and improve how users interact with technology. In today’s environment, innovation plays a critical role in identifying these problems and developing effective solutions. Understanding both the business purpose and the technical implementation of an application is essential for creating meaningful and functional mobile apps.

### Business Innovation in App Design

Innovation in app development begins with identifying a problem and designing a solution that provides value to users. For example, my application, SecureTrack, is designed to help individuals better understand and improve their personal cybersecurity habits. Many users are unaware of their security risks, such as weak passwords or lack of multi-factor authentication.

Before developing an app, it is important to understand the business problem being addressed. This process follows a structured approach known as the Software Development Life Cycle (SDLC), which includes planning, design, development, testing, and maintenance.

Additionally, developers must determine whether the application will operate locally on a device or utilize cloud-based services. Cloud-based applications allow for scalability, faster updates, and integration across systems, while local applications provide simplicity and offline functionality.

### Application Requirements and Planning

Developing an application requires careful planning and understanding of system requirements. This includes identifying the target audience, defining core functionality, ensuring device compatibility, and considering security needs.

For the SecureTrack application, the primary requirements include:

- User input for cybersecurity habits
- Risk evaluation logic
- Displaying results and recommendations
- Navigation between application screens

Understanding these requirements ensures that the application is both effective and user-friendly.


***

## Setting Up an Android Development Environment

Before beginning development, it is important to properly set up the Android development environment. This includes installing the necessary tools, configuring system settings, and ensuring that applications can be built and tested effectively.

The primary tool used for Android development is Android Studio, which includes the Android SDK, build tools, and emulator support. These components allow developers to write code, compile applications, and test them in a controlled environment.

Setting up the environment involves downloading Android Studio, installing required SDK components, configuring system variables, and verifying that the system is working correctly. Once configured, developers can create and run applications using either a virtual device or a physical Android device.

The following section provides a step-by-step walkthrough of how I set up my development environment.

## Step-by-Step: Installing Android Studio and Running Your First App

### Step 1: Download Android Studio

Go to the official Android Developer website and download Android Studio for your operating system.

<img width="1470" height="956" alt="M2_Step1_Download" src="https://github.com/user-attachments/assets/48943a56-6bdf-401b-a1b5-42213247c92c" />



### Step 2: Install and launch Android Studio

Install Android Studio using the default settings and launch the application to confirm it is working.

<img width="802" height="652" alt="M2_Step2_Install" src="https://github.com/user-attachments/assets/ac014141-d476-4139-8afe-02871297fb9e" />



### Step 3: Open or Create Project

Open your project (SecureTrack) or create a new project to access the development environment.

<img width="1470" height="956" alt="M2_Step3_IDE" src="https://github.com/user-attachments/assets/8ce3af34-873f-4bcb-a5b5-84bbd6cb8c16" />



### Step 4: Configure Emulator or Device

I configured an Android Virtual Device (AVD) using the Device Manager in Android Studio. The Device Manager allows you to create and manage virtual devices, which can be used to test applications in a simulated Android environment without requiring a physical device.

<img width="1470" height="956" alt="M2_Step4_Emulator_DeviceManager" src="https://github.com/user-attachments/assets/e0e8a3a3-439a-4687-9eef-3719abc74acd" />



### Step 5: Run the Application from Android Studio

I ran the application by clicking the Run button in Android Studio, which is located in the top toolbar. This action builds the project and launches the application on the selected emulator or connected device.

<img width="1470" height="956" alt="M2_Step5_RunCommand" src="https://github.com/user-attachments/assets/3e6ee5e5-f5f1-45c9-b52b-eb5883a82b85" />



### Step 6: View Application Output

I ran the application using the Android emulator. The emulator simulates a real device and allows testing of the application during development. The successful execution is shown by the “Hello Android!” message displayed on the screen.

<img width="920" height="956" alt="M2_Step6_Output" src="https://github.com/user-attachments/assets/24024ade-fec9-4719-81e6-525e9db7344c" />




## Conclusion

This project provided hands-on experience with setting up Android Studio and running a basic application. It reinforced the importance of understanding development environments and testing applications using virtual devices.