# Link Figma
[Softserve Academy Figma](https://www.figma.com/proto/jeANVHsysIwjV0iIncEMzr/softserve-Academy?page-id=0%3A1&node-id=15-9&node-type=canvas&viewport=215%2C876%2C0.07&t=7lmARIbRn3UA7C4X-1&scaling=min-zoom&content-scaling=fixed&starting-point-node-id=15%3A9&share=1&show-proto-sidebar=1)

# Softserve Academy - Frontend documentation

In this document we describe the important aspects of Softserve Academy’s mockups, focusing on the design elements, user interface (UI) details, and frontend development to create the project. The Figma mockups serve as the foundation for this documentation.

## 1. Mockup Overview

The Figma prototype of Softserve Academy presents a structured learning platform that prioritizes the user experience, ease of navigation, and clear presentation of content. The mockups include multiple key sections, such as:

- Home Page
- User Profile & Settings
- Course Search and Filtering
- Inside Content
![Inside Content](https://github.com/user-attachments/assets/975deabd-b727-4d18-a63c-15a6f9d63a27)

This mockup showcases the detailed mockup of a course in Softserve Academy. It provides an engaging and informative interface for learners to preview and begin the course. The page features a course preview video, course duration, language, and relevant tags to help users quickly assess its content. Additional course details such as the creator’s name, upload date, and a rating system with user reviews create transparency and help with decision-making. The "Start Now" button encourages immediate action, while the "Write a Review" and review section fosters community feedback. The clean and interactive layout enhances the user experience by offering all the necessary course details in an accessible format.

- Learning Route
![Learning Route Logged](https://github.com/user-attachments/assets/3de671f5-e993-408b-9458-a755cfc78b83)

The "Learning Routes" page in the Softserve Academy’s personalized learning experience. Features a tailored set of courses based on the user's chosen preferences such as content type, learning style, and weekly availability. The courses are grouped into categories like programming languages, tech development, and languages, with each section displaying the learning path progression from beginner to advanced topics. Users can track their progress through each course level, ensuring they are on a structured and focused journey toward mastering their selected skills. The dynamic and visually clear approach learning, allowing users to easily continue where they left off. The "Learning Path" button enables them to update their preferences, making this experience adaptive to their evolving needs.

- Learning Path Selection
![Learning Path](https://github.com/user-attachments/assets/4e30d76c-c945-4c89-81fb-544b925c5649)

The learning path in Softserve Academy is a critical feature that enhances the user experience by offering personalized, structured courses tailored to individual preferences, such as content type, learning style, and language. By allowing users to filter through a variety of options like guides, quizzes, or articles, and select their preferred mode of learning—whether autodidact, guided, or through challenges—users can focus on their specific learning goals and progress at their own pace. This approach ensures an engaging, adaptive learning experience that keeps users motivated and efficiently drives them toward their educational objectives.

## 2. Design Elements and UI Components

### Color Scheme:
The color palette is a mix of blues and greens with gradient transitions, providing a modern and inviting feel and based on the softserve website. These colors are used in different components for consistency:

- Primary Colors: Shades of blue and green.
- Accent Colors: Light grays and whites for backgrounds and text.
- Hover/Active States: Darker shades for clickable items.
  
### Icons and Buttons:
- Icons: Used for navigation, content types (guides, quizzes, articles), and actions (edit, delete, continue). Icons are simple, flat, and in line with the modern UI style.
- Buttons: Rounded corners with hover effects. Primary buttons (e.g., "Search," "Continue Learning") use a bold blue color with white text, while secondary buttons are lighter.

### Grid and Layout:
- The layout follows a grid system for responsiveness, ensuring that the platform is mobile-friendly and adjusts well to various screen sizes.
- Padding and Margins: Generous use of white space ensures the UI feels uncluttered, and elements are spaced out for better readability and accessibility.

### Navigation Bar:
- Fixed at the top with links to Home, About, Routes, and Pricing, along with a user account button.
- The navigation bar features gradient color and simple drop-downs for accessing the learning routes.

### Content Cards:
- Learning paths and courses are represented as content cards with relevant information, such as title, level, and a brief description. Cards have hover effects and progress bars showing completion.

## 3. Frontend Development Considerations

### Component Structure:
- Modular Components: Each section (e.g., Learning Path cards, User Profile) should be developed as reusable components to ensure scalability and maintainability.
- Props and State Management: In a framework like React or Vue, props should pass data between parent and child components. Global state management (e.g., Vuex for Vue or Context API for React) can be used to handle user data, preferences, and learning routes.

### Interactive Elements:
- Search & Filters: The search functionality and filters (topics, levels, hours, etc.) should be dynamic, using JavaScript to update the displayed courses based on user input.
- Learning Routes: Each learning route should be selectable, and clicking “Continue Learning” should take the user to the next course in their personalized path.

## 4. Key Sections and Functionalities

### Home Page:
- The landing page introduces Softserve Academy, providing high-level information about learning routes, available courses, and key features.
- The call-to-action (CTA) buttons like Start Learning and Explore Courses should be clearly visible and strategically placed.

### Learning Path Selection:
- Users can filter learning paths by content type (guides, quizzes, articles), learning style (autodidact, guided), and language. The search bar allows users to quickly find specific courses.
- Each learning path card shows the course title, level, and progress. Users can easily continue learning from where they left off.

### User Profile & Settings:
- The profile page contains user-specific information such as name, email, preferences (available learning time, education level), and a visual dashboard displaying current and target skills.
- Users can update their information or manage their learning preferences.

### Course Search and Filtering:
- A key feature that allows users to search and filter courses based on multiple criteria (e.g., topic, language, level).
- The search functionality should be fast and responsive, providing real-time filtering based on user inputs.

### Learning Routes:
- This section displays the user’s personalized learning journey. Each course has a progress tracker showing the percentage completed.
- The user can click on a course to resume learning, with courses dynamically updating based on user preferences and progress.

## Color Palette Section for Frontend Development
![Palette 1](https://github.com/user-attachments/assets/7ed4aa88-cc68-4612-918d-e7a19488c54f)


This color palette is inspired by the SoftServe project, focusing on clean, modern, and functional design principles. The palette has been segmented into specific roles for various elements in the user interface and different views.


### Primary UI Colors:
- Cyan (#40B0E6) and Green Light (#E1C7A5):  
   These colors are prominently used across the user interface (UI) for elements such as buttons, input fields, highlights, and progress bars. They are chosen to create a vibrant and approachable feel that aligns with user interaction. Their brightness makes them ideal for guiding users through tasks and indicating success or progress.

### Admin and Registration Views:
- Purple (#6213C8) and Orange (#C95B3D):  
   These colors are reserved for special sections like the Admin Dashboard and Registration/Authentication views. Purple adds a professional, distinguished tone, making it suitable for management-related actions, while Orange is used to draw attention to key actions like registering or handling admin alerts. Together, they ensure that administrative tasks and onboarding processes stand out and are easily recognizable.

### Background and Footer:
- White darker (#FDFAFA) and Black (#000000):  
   White serves as the primary background color, providing a clean and minimal canvas that lets other colors stand out, while Black is used for text and footer sections, ensuring high contrast and readability. This combination maintains clarity and structure throughout the site, regardless of content density.


### Special Buttons and Links:
- Dark Blue (#15309F):  
   This deep blue is used specifically for important buttons and hyperlinks, providing a sense of importance and actionability. It is typically applied to call-to-action buttons and key navigation links, where user engagement is encouraged.

### Overall Design Principles:
This palette creates a balance between vibrant, attention-grabbing colors for user interaction and more neutral tones that enhance readability and usability. Each color serves a distinct role, ensuring a cohesive user experience while maintaining a polished, professional interface. The combination of functional UI colors with accent colors for admin and registration views provides clear visual hierarchies and guides users through their journey.


## Conclusion

This documentation outlines the core design principles and frontend development considerations for the Softserve Academy platform, as presented in the Figma mockups. By adhering to these guidelines, the development team can ensure the platform is visually cohesive, functional, and optimized for user engagement across all devices.

