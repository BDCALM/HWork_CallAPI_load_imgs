# React Assignment: Display Photos from Lorem Picsum and Show Photo Details

## Overview
This assignment focuses on building a small React application that fetches photos from the public Lorem Picsum API and displays them in a responsive grid. The app should support infinite scrolling, allow users to view detailed information about a specific photo, and provide smooth navigation between routes.  
For beginners, this exercise helps reinforce essential React concepts such as component structure, props, state management, React Hooks (especially `useState`, `useEffect`, `useRef`, and possibly custom hooks), basic routing, and API consumption with pagination.

You will also practice handling asynchronous operations, managing loading/error states, and creating a clean and responsive UI.

---

## Learning Concepts (For React Beginners)
- How to structure components in a small React project  
- Using **React Hooks**:
  - `useState` for local state  
  - `useEffect` for calling APIs  
  - `useRef` or intersection observers for infinite scroll  
- How to perform **API calls** (`fetch`, `async/await`)  
- Handling **pagination** using API parameters (e.g., `?page=1&limit=30`)  
- Implementing **React Router** to navigate between pages  
- Managing loading, errors, and end-of-list states  
- Basic responsive UI design using Tailwind, Bootstrap, or Material UI  

---

## Objective
Build a React application that retrieves a list of photos from the Lorem Picsum API and displays them. When the user clicks on any photo, they should be taken to a detailed view showing full information about that photo.

---

## Requirements

### 1. Display a Grid/List of Photos
- Fetch a list of photos from the official Lorem Picsum API.
- Show the photos in a responsive grid or list layout.
- Each photo should display:
  - A thumbnail image
  - The author's name

### 2. Infinite Scroll
- As the user scrolls, automatically load more photos.
- Use pagination with the API’s `page` parameter.
- Show a loading indicator while new photos are being fetched.
- Handle the case when no additional photos are available.

### 3. View Photo Details on Click
When a user clicks a photo:
- Navigate to a detail page for that specific photo.
- Display:
  - Full-size image
  - Photo title (or placeholder)
  - Author’s name
  - Description (or placeholder)

### 4. Navigation and Routing
- Use React Router (or an equivalent solution).
- Provide clear and meaningful URLs:
  - `/photos` → list view  
  - `/photos/:id` → detailed view  

### 5. API Integration
- Fetch both list data and individual photo details through the Picsum API.
- Handle loading and error states cleanly.

### 6. Styling and Responsiveness
- UI must work well on desktop and mobile.
- Use a CSS framework if desired (Tailwind, Bootstrap, MUI).
- Visual styling is secondary to functionality, but should be clean and usable.

---

## Rubric

| Criteria | Description | Points |
|---------|-------------|--------|
| API Integration | Successfully fetches data, handles loading and errors | 1 |
| Photo Grid/List Display | Shows photos responsively with author info | 2 |
| Infinite Scroll | Works smoothly with clear loading indicators | 1 |
| Photo Details View | Displays full information and provides good UX | 2 |
| Routing and Navigation | Clean, intuitive URL structure | 1 |
| Styling and Responsiveness | Fully responsive UI with reasonable styling | 1 |
| Code Quality | Clean structure, reusable components, comments, best practices | 1 |
| Public Hosting | App deployed on a public hosting platform | 1 |

Total: **10 points**

---
