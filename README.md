# Social Media App

A modern social media application built with React. Features user authentication, post sharing, user profiles, likes, comments, and follow/unfollow functionality.

## Features

- **User Authentication**: Secure login and signup with token-based authentication
- **Home Feed**: Browse posts from all users with images, captions, likes, and comments
- **Create Posts**: Share images with captions
- **User Profiles**: View user profiles with posts, followers, and following counts
- **Post Details**: Full post view with interactive like and comment functionality
- **Follow/Unfollow**: Connect with other users

## Tech Stack

- React 18
- React Router DOM for navigation
- Axios for API calls
- Vite for build tooling
- Modern CSS for responsive design

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

3. Open your browser and navigate to `http://localhost:3000`

## Project Structure

```
src/
├── components/      # Reusable components (Navbar, PostCard)
├── context/         # React context (AuthContext)
├── pages/           # Page components (Login, Signup, HomeFeed, etc.)
├── utils/           # Utility functions (API calls)
├── App.jsx          # Main app component with routing
├── main.jsx         # Entry point
└── index.css        # Global styles
```

## Default Credentials

For testing purposes, you can use:
- Email: `john@example.com` / Password: `password123`
- Email: `jane@example.com` / Password: `password123`

Or create a new account through the signup page.

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build

## Development Notes

This application currently uses mock data stored in `src/utils/api.js` for demonstration purposes. The API functions simulate network requests with delays to mimic real API behavior.

In a production environment, you would:
- Replace the mock API with actual backend endpoints
- Implement proper error handling and loading states
- Add image upload functionality instead of URL-based images
- Implement proper authentication tokens and refresh logic
- Add pagination for posts and comments
- Implement real-time updates for likes and comments

