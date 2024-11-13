# Manual testing

### **Title:** User Registration and Login Test on Softserve Academy

**Description:** Verify that users can register and log in to the Softserve Academy platform without any issues. The test includes creating a new user account and testing the login functionality with the newly created credentials.

**Test Steps:**

- Navigate to the Softserve Academy registration page.
- Enter the following information in the registration form:
- Name: "cock"
- Email: "c@c.com"
- Password: 1234
- Confirm Password: 1234
- Click the "Register" button to create the account.
- After registration, navigate to the login page.
- Enter the email and password used during registration.
- Click the "Login" button to log in.

**Expected Result:**

The system successfully creates the user account without errors.
The user is redirected to the main screen of Softserve Academy upon successful registration.
After logging in, the user gains access to the platform without any issues.

**Actual Result:**

The test was executed without errors; the registration and login process worked correctly as expected.

<img src="https://github.com/user-attachments/assets/ae6137aa-f95f-4726-8be2-2105786a0a53" alt="test" width="400">
<img src="https://github.com/user-attachments/assets/be0f6688-b00d-4b26-b7cc-72346533b6ae" alt="test" width="400">
<img src="https://github.com/user-attachments/assets/e4cde7d9-7f09-4517-a56a-5448696dd7f8" alt="test" width="400">

### **Title:** User Profile Update Test on Softserve Academy

**Description:** Verify that a logged-in user can update their profile by changing their name and uploading a profile picture on the Softserve Academy platform.

**Test Steps:**

- Log in to the Softserve Academy platform using the previously created account (Email: "c@c.com", Password: "****").
- Navigate to the profile update section.
- In the "Update Profile" form, change the name from "cock" to "cockcano".
- Upload a new profile picture by selecting an image file.
- Click the "Update Profile" button to save the changes.
- Return to the main account information page to verify the updated profile details.

**Expected Result:**

The system successfully updates the user’s profile with the new name and displays the uploaded profile picture.
The updated name "cockcano" and profile picture should be visible in the account information section.

**Actual Result:**

The test was executed without errors; the profile update, including the name change and photo upload, worked as expected.

<img src="https://github.com/user-attachments/assets/37f04c0f-f037-4346-8ebd-e1ab5691677d" alt="test" width="400">
<img src="https://github.com/user-attachments/assets/d1101581-074a-4f3a-b260-a78bbb0d5aa0" alt="test" width="400">

### **Title:** User Learning Preferences Update Test on Softserve Academy

**Description:** Verify that a logged-in user can update their learning preferences on the Softserve Academy platform and that multiple updates work as expected without any issues.

**Test Steps:**

Log in to the Softserve Academy platform using the user account.
Navigate to the "Edit Preference" section.
Set the following preferences:
Media type: Text
Content type: Summary
Learning type: Challenges
Time per Week (Minutes): 6000
Time per Session (Minutes): 600
Click the "Update Preferences" button to save the changes.
Verify that the updated preferences are saved correctly.
Change the preferences again with the following values:
Media type: Video
Content type: Guides
Learning type: Autodidact
Time per Week (Minutes): 6000
Time per Session (Minutes): 600
Click the "Update Preferences" button again.
Verify that the new preferences are saved without any errors.

**Expected Result:**

The system successfully saves and displays the updated learning preferences each time.
No errors occur when updating preferences multiple times.

**Actual Result:**

The test was executed without errors; the learning preferences were successfully updated each time as expected.

<img src="https://github.com/user-attachments/assets/d620b903-50ec-4d5e-bc0f-a27d1422b335" alt="test" width="400">
<img src="https://github.com/user-attachments/assets/d2fa34d3-d9c0-4741-adf1-e11079f20633" alt="test" width="400">

### **Title:** Update Current and Target Skills Test on Softserve Academy

**Description:** Verify that a logged-in user can successfully update both their current skills and target skills on the Softserve Academy platform.

**Test Steps:**

- Log in to the Softserve Academy platform using the user account.
- Navigate to the "Update Current Skills" section.
- Set the following current skills:
- Python - Level 1
- MySQL - Level 1
- Click the "Update Current Skills" button to save the changes.
- Verify that the updated current skills are displayed correctly on the profile.
- Navigate to the "Update Target Skills" section.
- Set the following target skills:
- Python - Level 5
- MySQL - Level 5
- C++ - Level 5
- Java - Level 5
- Click the "Update Target Skills" button to save the changes.
- Verify that the updated target skills are displayed correctly on the profile.

**Expected Result:**

The system successfully saves and displays the updated current and target skills on the profile.
Each skill level is displayed as selected, with no errors during the update process.

**Actual Result:**

The test was executed without errors; both current and target skills were updated and displayed as expected.

<img src="https://github.com/user-attachments/assets/873a8d22-a7f6-496a-b0ca-030889e5e2bd" alt="test" width="400">
<img src="https://github.com/user-attachments/assets/98ca4a68-28d6-4d3e-8647-7160e161afdb" alt="test" width="400">
<img src="https://github.com/user-attachments/assets/7563a399-de6e-4376-b908-1d3f1b519188" alt="test" width="400">
<img src="https://github.com/user-attachments/assets/31e57eee-6702-4000-ab85-d8213b7509d5" alt="test" width="400">

### **Title:** Generate Personalized Learning Route Test on Softserve Academy

**Description:** Verify that a logged-in user can generate a personalized learning route after updating their skills on the Softserve Academy platform.

**Test Steps:**

- Log in to the Softserve Academy platform using the user account.
- Ensure that current and target skills have been updated (e.g., Python - Level 5, MySQL - Level 5, C++ - Level 5).
- Navigate to the "Generate Learning Routes" section.
- Click the "Go to Learning Route" button to access the learning route generation page.
- Click the "Generate Learning Routes" button to create a personalized route based on the updated skills.

**Expected Result:**

The system successfully generates a personalized learning route that aligns with the updated current and target skills.
The generated route displays relevant skills and resources tailored to the user’s preferences and skill levels.

**Actual Result:**

The test was executed without errors; the personalized learning route was created successfully as expected.

<img src="https://github.com/user-attachments/assets/19c79085-c7d5-4e75-8c66-0b1b33b22555" alt="test" width="400">
<img src="https://github.com/user-attachments/assets/16921e6a-e2fd-4be1-87fc-6e040753103f" alt="test" width="400">

### **Title:** Python Learning Route Progress and Content Interaction Test on Softserve Academy

**Description:** Verify that a user can access, interact with, and complete contents in a learning route on the Softserve Academy platform. The test includes commenting on content, checking progress updates, and ensuring the progress bar reflects completion accurately.

**Test Steps:**

- Log in to the Softserve Academy platform and navigate to the Python learning route (Level 5).
- Open the first content item, "Python Introduction."
- Leave a comment on the content with a message, e.g., "What a great tutorial."
- Return to the main Python learning route page.
- Verify that the progress bar updates to reflect partial completion.
- Open additional content items sequentially: "The Python Tutorial - Python 3.13.0", "Automate the Boring Stuff with Python", "Python Syntax", "Python Variables"
- After each content item is opened, return to the main route page and check the progress bar for updates.
- Continue until all content items in the route are marked as completed.
- Verify that the progress bar reaches 100% upon completion of all items.

**Expected Result:**

Each time content is opened, the system tracks the user’s progress and updates the progress bar accurately.
Comments are saved successfully and displayed on the content.
Upon opening all content items, the progress bar displays 100% completion.

**Actual Result:**

The test executed without errors; the progress bar updated as expected with each content interaction, and reached 100% upon completion of all items. Comments were also saved and displayed correctly.

<img src="https://github.com/user-attachments/assets/96d58ec7-fca7-4e93-98b8-baf24eb4fc04" alt="test" width="400">
<img src="https://github.com/user-attachments/assets/05ea1cca-ee0c-4d6c-a4a6-c02b4a916819" alt="test" width="400">
<img src="https://github.com/user-attachments/assets/ef77ac21-ccad-4def-b333-a401ef9a5e06" alt="test" width="400">
<img src="https://github.com/user-attachments/assets/7370bd36-3733-4fc5-972b-358a51eeb921" alt="test" width="400">
<img src="https://github.com/user-attachments/assets/7cc7c0e9-ed0a-4939-89ae-b14c29b7fb93" alt="test" width="400">
<img src="https://github.com/user-attachments/assets/963db275-68ae-4285-b33e-bab9d5a8be19" alt="test" width="400">



<img src="" alt="test" width="400">
<img src="" alt="test" width="400">

# Usability testing