# Blog Editor Website – Development Plan

## 1. Project Overview

 Blog Craft is a frontend web application developed using React.js. It allows readers to browse and read blog posts, while writers can create, edit, publish, and manage their own posts.

The application will have a simple, user-friendly interface with easy navigation between different pages.

## 2. Pages and Main Features

### 2.1 Home Page (Post List)

- Display the main navigation bar.
- Show all published posts as cards.
- Provide a search bar to find posts by title.
- Include category filters (Technology, Study Tips, Campus Life).
- Allow users to open a post.
- Include a footer.

### 2.2 Post Detail Page

- Display the post title, author, date, and category.
- Show the cover image and full content.
- Provide an Edit button for the author.
- Provide a comments section (optional).
- Include a link back to the Home Page.

### 2.3 Editor Page

- Provide title and content fields.
- Include a formatting toolbar.
- Allow the writer to choose a category and add tags.
- Allow a cover image to be uploaded.
- Provide Save Draft and Publish buttons.
- Validate the required fields.

### 2.4 My Posts Page

- Display the writer's drafts and published posts.
- Show the status of each post.
- Allow the writer to edit a post.
- Allow the writer to delete a post after confirmation.
- Provide a New Post button.

### 2.5 Login Page

- Provide email and password input fields.
- Include a Remember Me option.
- Provide a Forgot Password link.
- Include a Login button.
- Provide an option to create a new account.
- Validate login form inputs.

## 3. Reusable UI Components

The following reusable components will be developed to maintain consistency across the application:

- Navbar – Navigation between pages.
- Footer – Displays website information.
- Layout – Common structure with Navbar and Footer.
- PostCard – Displays title, author, date, and short description.
- Button – Reusable buttons for different actions.
- SearchBar – Allows users to search for posts.
- InputField – Reusable form input fields.
- EditorToolbar – Text formatting buttons.

## 4. Navigation and User Flow

The application will follow this navigation flow:

- Users enter the Home Page.
- Users search or filter the post list.
- Users select a post to read it.
- Writers log in through the Login Page.
- Writers open the Editor to create a post.
- Writers save it as a draft or publish it.
- Writers manage their posts on the My Posts Page.

Navigation links will be provided through the common navigation bar.

## 5. Functional Requirements and Form Validations

### 5.1 Functional Requirements

- Display posts in an organised layout.
- Navigate between all five pages.
- Search and filter posts.
- View a full post.
- Create, edit, and delete posts.
- Save drafts and publish posts.
- Keep posts after a page refresh using localStorage.

### 5.2 Form Validations

- Email address must follow a valid email format.
- Password field must not be empty.
- Post title must not be empty.
- Post content must not be empty.
- A category must be selected before publishing.
- Cover image must be an image file.

## 6. Suggested Project Folder Structure
text
```
blogcraft/
│
├── public/
│
├── src/
│   ├── components/
│   │   ├── Navbar.jsx
│   │   ├── Footer.jsx
│   │   ├── Layout.jsx
│   │   ├── PostCard.jsx
│   │   ├── Button.jsx
│   │   ├── SearchBar.jsx
│   │   ├── InputField.jsx
│   │   └── EditorToolbar.jsx
│   │
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── PostDetail.jsx
│   │   ├── Editor.jsx
│   │   ├── MyPosts.jsx
│   │   └── Login.jsx
│   │
│   ├── assets/
│   ├── App.jsx
│   ├── data.js
│   ├── index.css
│   └── main.jsx
│
├── index.html
├── package.json
└── README.md
```

## 7. Technologies Required

- HTML5 – Basic web page structure.
- CSS3 – Styling and responsive layouts.
- JavaScript – Application functionality.
- React.js – Building reusable UI components.
- Vite – Development server and project setup.React Router DOM – Navigation between pages.
- localStorage – Saving posts in the browser.
- VS Code – Code editor.
- Git and GitHub – Version control and project management.

## 8. Development and Testing Order

### 8.1 Development Order

- Set up the React project using Vite.
- Create the project folder structure.
- Develop the Navbar, Footer, and Layout components.
- Develop the Home Page.
- Develop the Post Detail Page.
- Develop the Editor Page.
- Develop the My Posts Page.
- Develop the Login Page.
- Connect all pages using React Router DOM.
- Implement the required functionality.
- Apply CSS styling to all pages.

### 8.2 Testing Order

- Check whether all five pages load correctly.
- Test navigation between pages.
- Check post search and filtering.
- Test creating, editing, and publishing a post.
- Test saving drafts and deleting posts.
- Check that posts remain after a refresh.
- Test editor form validations.
- Test login form validations.
- Check the website layout and responsiveness.

## 9. Expected Outcome

- The expected outcome is a simple, functional, and user-friendly blog website with five connected pages.

- Users should be able to browse and read posts, while writers should be able to create, publish, and manage their posts through an organised interface.

- The project will be developed step by step using React.js and related frontend technologies.
