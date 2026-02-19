# Travel Recommendations Website

A beautiful, responsive travel recommendations website built with HTML, CSS, and JavaScript for the Coursera JavaScript Programming Essentials course.

## Project Overview

This project demonstrates web development fundamentals including:

- Multi-page website with HTML5
- Responsive design with CSS3
- Interactive features with vanilla JavaScript
- Form validation and submission
- Mobile-friendly navigation

## Features

### ✅ 1. **Three Pages** (Home, About Us, Contact Us)

- **Home Page**: Introduction section with beautiful welcome message
- **About Us Page**: Team profiles, company mission, values, and statistics
- **Contact Us Page**: Email contact form with validation and contact information

### ✅ 2. **Navigation Bar** (6 points worth)

- Responsive navigation with smooth styling
- Active page highlighting
- Hamburger menu for mobile devices
- Sticky navbar that follows scroll
- Smooth transitions and hover effects

### ✅ 3. **Home Page Features**

- **Introduction**: Welcome section with inspiring travel message
- **Beach Recommendation**: Two beautiful beach images with descriptions
  - Maldives Beach
  - Bora Bora Lagoon
- **Temple Recommendation**: Two ancient temple images with descriptions
  - Angkor Wat
  - Taj Mahal
- **Country Recommendation**: Two country destination images with descriptions
  - Japan
  - Greece

### ✅ 4. **About Us Page Elements** (2 points)

- Company mission and vision
- Team member profiles with images
- Company values list
- Experience statistics
- Professional branding

### ✅ 5. **Contact Us Page Email Form** (1 point)

- Full-featured contact form with:
  - Name field (required)
  - Email field (required, with validation)
  - Phone field (optional)
  - Subject field (required)
  - Message textarea (required)
  - Validation for all required fields
  - Success/error messages
  - Form reset after submission

### ✅ 6. **JavaScript Features**

- Form validation with error messages
- Email format validation
- Hamburger menu toggle for mobile
- Active page detection for navigation
- Smooth scroll animations
- Intersection Observer for scroll-based animations
- Console logging of form submissions
- User-friendly feedback messages

## Technologies Used

- **HTML5**: Semantic markup and structure
- **CSS3**: Flexbox, Grid, gradients, animations, and responsive design
- **JavaScript (ES6)**: DOM manipulation, event handling, form validation

## File Structure

```
JavaScript Project/
├── index.html           # Home page
├── about.html          # About Us page
├── contact.html        # Contact Us page
├── style.css           # All CSS styling
├── script.js           # JavaScript functionality
└── README.md           # This file
```

## How to Use

1. **Clone or download the repository**
2. **Open in a web browser**:
   - Simply open `index.html` in your preferred web browser
   - Or use a local server (Python, Node.js, etc.)
3. **Navigate between pages** using the navigation bar
4. **Test the contact form** by filling out and submitting
5. **View the responsive design** by resizing the browser window

## Responsive Design

The website is fully responsive and works on:

- Desktop computers (1200px and above)
- Tablets (768px to 1199px)
- Mobile phones (480px to 767px)
- Extra small devices (below 480px)

## Form Validation Rules

The contact form validates:

- **Name**: Required, minimum 2 characters
- **Email**: Required, must be valid email format (contains @ and .)
- **Subject**: Required, minimum 5 characters
- **Message**: Required, minimum 10 characters
- **Phone**: Optional field

## JavaScript Functionality

### Navigation

- `hamburger.addEventListener('click')`: Toggles mobile menu
- Active link highlighting based on current page

### Form Validation

- `isValidEmail()`: Validates email format using regex
- `showError()`: Displays error messages for invalid fields
- `clearErrors()`: Clears all error messages
- `submitForm()`: Handles successful form submission

### Animations

- Scroll animations using Intersection Observer API
- Fade-in effects for cards and sections
- Hover effects for interactive elements

## Deployment Instructions

### GitHub Pages Deployment

1. **Create a GitHub Repository**:
   - Go to [GitHub](https://github.com/)
   - Create a new repository named `travel-recommendations` or similar
   - Keep it public

2. **Push Your Code**:

   ```bash
   git init
   git add .
   git commit -m "Initial commit: Travel recommendations website"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/travel-recommendations.git
   git push -u origin main
   ```

3. **Enable GitHub Pages**:
   - Go to repository Settings
   - Scroll to "GitHub Pages" section
   - Select "Deploy from a branch"
   - Choose `main` branch
   - Click Save

4. **Your website will be available at**:
   - `https://YOUR_USERNAME.github.io/travel-recommendations/`

## Submission Requirements

For the Coursera assignment, provide:

1. **GitHub Repository URL** (with https://):
   - Example: `https://github.com/YOUR_USERNAME/travel-recommendations`

2. **GitHub Pages URL** (with https://):
   - Example: `https://YOUR_USERNAME.github.io/travel-recommendations/`

## Credits

- Images sourced from Unsplash (https://unsplash.com)
- Course: Coursera JavaScript Programming Essentials
- Created as part of final project assignment

## License

This project is available for educational purposes.

## Support

For questions or issues, please:

1. Check the code comments in HTML, CSS, and JavaScript files
2. Review the form validation logic in `script.js`
3. Verify all images are loading correctly from Unsplash

## Future Enhancements

Possible improvements for the future:

- Add a backend server to store form submissions
- Implement user authentication
- Add image upload functionality
- Create a booking system
- Add search and filter functionality
- Implement dark mode toggle
- Add multi-language support
