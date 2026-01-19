# TypoRush - Typing Speed Tracker

A modern, interactive web application designed to help users improve their typing speed and accuracy through timed typing tests and competitive leaderboards.

## Overview

TypoRush is a typing speed tracking application that challenges users to test and improve their typing skills. Whether you're a beginner looking to improve or an advanced typist aiming for speed records, TypoRush offers multiple test durations to suit your needs.

## Features

### Core Features
- **Multiple Test Durations**: Choose between 1, 3, and 5-minute typing tests
- **Real-Time Metrics**:
  - Words Per Minute (WPM) calculation
  - Accuracy percentage tracking
  - Mistake counting and highlighting
  - Live timer display
- **User Authentication**: Secure login and signup with local storage for persistent user data
- **Leaderboard System**: View your ranking among all users and track progress
- **Personalized Experience**: Personalized welcome messages and username display
- **Responsive Design**: Seamless experience across all devices

## Project Highlights

- **Collaborative Development**: Built with a focus on consistency in design and functionality across all pages
- **User-Centric Design**: Clean, intuitive interface with smooth animations and transitions
- **Progress Tracking**: Comprehensive scoring system integrated with the leaderboard
- **Modern Tech Stack**: Built with vanilla JavaScript, jQuery, and CSS

## Technology Stack

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Libraries**: jQuery 3.6.0
- **Storage**: Browser Local Storage for user data persistence
- **Styling**: Custom CSS with responsive design and animations

## Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- No server installation required

### Installation

1. Clone the repository:
   ```
   git clone https://github.com/Smarty6452/TypoRush.git
   ```

2. Navigate to the project directory:
   ```
   cd TypoRush
   ```

3. Open `pages/index.html` in your web browser or use a local server

### Running with a Local Server

For development, you can use Python's built-in server:

```
python -m http.server 8000
```

Then visit `http://localhost:8000/pages/index.html`

## Project Structure

```
TypoRush/
├── pages/
│   ├── index.html          # Home page with test selection
│   ├── login.html          # User login page
│   ├── signup.html         # User registration page
│   ├── leaderboard.html    # Leaderboard display
│   └── test.html           # Typing test interface
├── js/
│   ├── index.js            # Home page functionality
│   ├── auth.js             # Authentication logic
│   ├── leadership.js       # Leaderboard functionality
│   ├── test.js             # Typing test logic
│   └── utils.js            # Utility functions
├── css/
│   └── styles.css          # Global styling
└── README.md               # Project documentation
```

## How to Use

1. **Sign Up**: Create a new account with your username and password
2. **Log In**: Access your account with your credentials
3. **Select Test Duration**: Choose between 1, 3, or 5-minute tests from the home page
4. **Complete the Test**: Type the provided text as accurately and quickly as possible
5. **View Results**: Your score is automatically saved and displayed on the leaderboard
6. **Check Leaderboard**: Visit the leaderboard to see your ranking and top performers

## Scoring System

- **WPM (Words Per Minute)**: Calculated based on typed characters
- **Accuracy**: Percentage of correctly typed characters
- **Mistakes**: Number of incorrect characters identified
- **Final Score**: Combination of WPM and accuracy metrics

## Features in Detail

### Test Types
- **1-Minute Test**: Quick warm-up challenge
- **3-Minute Test**: Mid-length test for consistency
- **5-Minute Test**: Full endurance test

### Leaderboard
- Top 10 performers globally
- Personal ranking display
- Score tracking over time
- Persistent score storage

## Browser Compatibility

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## Data Storage

All user data is stored locally in your browser using LocalStorage. No data is transmitted to external servers.

## Future Enhancements

- Multi-language support
- Custom text input for tests
- Difficulty levels
- Theme customization
- Social sharing features
- Backend integration for cloud storage
- Mobile app version

## Contributing

Contributions are welcome! Please feel free to submit issues and enhancement requests.

## License

This project is open source and available under the MIT License.

## Support

For issues, questions, or suggestions, please visit the GitHub repository: https://github.com/Smarty6452/TypoRush

