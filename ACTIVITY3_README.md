# Activity 3: The Ordinary Skincare React App

## Overview
This is a complete conversion of "The Ordinary Skincare" website from vanilla HTML/CSS/JavaScript (Activities 1 & 2) into a modern React single-page application with component-based architecture, state management, and event handling.

---

## Project Structure

```
src/
├── components/
│   ├── Header.js           # Navigation + Theme Toggle
│   ├── Hero.js             # Hero section with CTA
│   ├── Carousel.js         # Product carousel/slider
│   ├── ProductCard.js      # Reusable product card (props)
│   ├── ProductGrid.js      # Grid of products with data
│   ├── Concerns.js         # Common concerns section
│   ├── About.js            # About section
│   ├── Newsletter.js       # Newsletter with form validation
│   ├── FAQ.js              # Expandable FAQ section
│   ├── Footer.js           # Footer with links
│   └── Modal.js            # Reusable modal component
├── App.js                  # Main app component (state management)
├── App.css                 # All styling (light & dark themes)
├── index.js                # React entry point
└── index.css               # Base styles

public/
├── images/                 # Product images
└── index.html              # HTML template
```

---

## Core Features Implemented

### ✅ Component Structure (5+ Reusable Components)
1. **Header** - Navigation bar with theme toggle and cart icon
2. **ProductCard** - Reusable product component (receives data via props)
3. **Carousel** - Auto-rotating product slider with controls
4. **Modal** - Reusable modal popup for feedback
5. **FAQ** - Expandable accordion section
6. **All Section Components** - Hero, ProductGrid, Concerns, About, Newsletter, Footer

### ✅ Props (Data Driven Components)
- **ProductCard**: Receives `product` object with title, image, price, benefits, badge
- **ProductGrid**: Passes product data array to ProductCard components
- **Header**: Receives `onThemeToggle` function and `currentTheme` state
- **All Modal-triggering components**: Receive `showModal` function via props

### ✅ State Management & Events

#### 1. **Button Interactions (Feature 1)**
- Hero "Build My Regimen" button → Shows modal
- Product "Add To Cart" buttons → Shows modal with product name
- About "Look Inside Our Lab" button → Shows custom modal
- Implemented in `Hero.js`, `ProductCard.js`, `About.js`
- All managed through App.js global `showModal` state

#### 2. **Form Validation (Feature 2)**
- Newsletter subscription form with email validation
- State tracking for form errors
- Regex email validation: `/^[^\s@]+@[^\s@]+\.[^\s@]+$/`
- Real-time error display and input highlighting
- Success modal on valid submission
- Implemented in `Newsletter.js` with `useState` hook

#### 3. **Theme Toggle / localStorage (Feature 3)**
- Dark mode and light mode toggle in header
- Persistent storage using `localStorage`
- CSS variables for dynamic theming with `[data-theme="dark"]`
- Toggles entire UI color scheme
- Implemented in `App.js` with `useEffect` for persistence

#### 4. **Show/Hide Sections - Conditional Rendering (Feature 4)**
- FAQ items expand/collapse on click
- State tracks which item is expanded (`expandedIndex`)
- Smooth height animation
- Only one FAQ item can be open at a time
- Implemented in `FAQ.js` with conditional `{expandedIndex === index && ...}`

#### 5. **Bonus: Image Carousel with Auto-Rotation (Feature 5)**
- Auto-rotating carousel changes slide every 5 seconds
- Manual navigation with prev/next buttons
- Dot indicators for jump navigation
- Smooth fade transitions between slides
- Pause/resume on user interaction
- Implemented in `Carousel.js` with `useEffect` and `useState`

---

## React Patterns Used

### useState Hook
```javascript
// Theme management
const [theme, setTheme] = useState(() => localStorage.getItem('theme') || 'light');

// Modal management
const [modal, setModal] = useState({ isOpen: false, title: '', message: '' });

// Form validation
const [email, setEmail] = useState('');
const [errors, setErrors] = useState([]);

// FAQ expanded state
const [expandedIndex, setExpandedIndex] = useState(null);

// Carousel current slide
const [currentSlide, setCurrentSlide] = useState(0);
```

### useEffect Hook
```javascript
// Persist theme to localStorage
useEffect(() => {
  localStorage.setItem('theme', theme);
  document.documentElement.setAttribute('data-theme', theme);
}, [theme]);

// Auto-rotate carousel
useEffect(() => {
  const timer = setInterval(() => {
    setCurrentSlide(prev => (prev + 1) % slides.length);
  }, autoPlayDelay);
  return () => clearInterval(timer);
}, [slides.length]);
```

### Component Props
```javascript
// Header receives callbacks and state
<Header onThemeToggle={toggleTheme} currentTheme={theme} />

// ProductCard receives data and callbacks
<ProductCard product={product} showModal={showModal} />

// Modal receives state and callback
<Modal title={modal.title} message={modal.message} onClose={closeModal} />
```

### Conditional Rendering
```javascript
// Modal only renders when open
{modal.isOpen && <Modal ... />}

// FAQ answer only shows when expanded
{expandedIndex === index && <div className="faq-answer">...</div>}

// Form errors display conditionally
{errors.length > 0 && <div className="form-errors">...</div>}
```

---

## Styling Features

### Responsive Design
- Mobile-first approach with breakpoints at 1200px, 768px, 480px, 320px
- CSS Grid for product layouts
- Flexbox for navigation and headers
- Aspect-ratio for consistent image dimensions

### Dark Theme Support
- Complete dark mode implementation
- CSS variables for easy theming
- Data attribute selector: `[data-theme="dark"]`
- All components adapt to theme automatically
- Theme persists via localStorage

### Interactive Effects
- Hover animations on buttons and cards
- Smooth transitions and fade effects
- Carousel slide animations
- Modal entrance animations
- FAQ smooth height transitions

---

## Component Statistics

| Component | Props | State | Features |
|-----------|-------|-------|----------|
| Header | 2 | 0 | Navigation, Theme Toggle |
| Hero | 1 | 0 | CTA Button, Modal |
| Carousel | 1 | 2 | Auto-rotate, Manual nav, Dots |
| ProductCard | 2 | 0 | Product display, Add to Cart |
| ProductGrid | 1 | 0 | Product data array, Card mapping |
| Concerns | 0 | 0 | Concern cards display |
| About | 1 | 0 | CTA Button, Modal |
| Newsletter | 1 | 2 | Form validation, Email state |
| FAQ | 0 | 1 | Expandable items |
| Modal | 3 | 0 | Popup display, Close handler |
| Footer | 0 | 0 | Static footer content |
| **App** | 0 | 3 | Theme, Modal, Global state |

**Total: 11 components | 15 props used | 8 state variables | 5+ interactive features**

---

## How to Run

### Start Development Server
```bash
cd c:\Users\Aditya\Desktop\the-ordinary-react
npm start
```

The app will open at `http://localhost:3000`

### Build for Production
```bash
npm run build
```

---

## Key Improvements Over Vanilla JS

| Feature | Vanilla JS | React |
|---------|-----------|-------|
| DOM Manipulation | Manual `getElementById`, `innerHTML` | State-driven rendering |
| Component Reusability | Copy-paste code | Props-based reuse |
| Theme Switching | Manual DOM updates | CSS variables + state |
| Form Handling | Event listeners + manual validation | useState + controlled inputs |
| State Management | Window global objects | React hooks |
| Performance | Manual optimization | React optimization |
| Code Maintenance | Scattered across js file | Component organization |

---

## Testing the Features

### 1. Button Interactions
- Click "Build My Regimen" → Modal appears
- Click "Add To Cart" on any product → Modal shows product name
- Click "Look Inside Our Lab" → Custom modal appears

### 2. Form Validation
- Try submitting empty email → Error displayed
- Try invalid email format → Error displayed
- Submit valid email → Success modal with message

### 3. Theme Toggle
- Click moon/sun icon in header → Page switches to dark/light mode
- Refresh page → Theme persists (localStorage)

### 4. FAQ Expansion
- Click any FAQ question → Answer expands with animation
- Click another → Previous closes, new opens
- Click expanded item → Closes

### 5. Carousel
- Auto-rotates every 5 seconds
- Click arrow buttons to navigate manually
- Click dot indicators to jump to specific slide
- All transitions are smooth

---

## Mandatory Requirements Met ✅

- [x] **5+ Components**: Header, Hero, Carousel, ProductCard, ProductGrid, Concerns, About, Newsletter, FAQ, Modal, Footer
- [x] **Props Usage**: ProductCard receives product data, Header receives theme callbacks
- [x] **State Management**: Theme, Modal, Form validation, FAQ expansion, Carousel index
- [x] **4 Interactive Features**:
  1. Button interactions with modals
  2. Form validation with error states
  3. Theme toggle with localStorage
  4. Expandable FAQ sections
- [x] **Bonus**: Image carousel with auto-rotation and localStorage persistence

---

## Files Summary

- **App.js**: 70 lines - Main app, state management, component composition
- **Header.js**: 35 lines - Navigation with theme toggle
- **Hero.js**: 25 lines - Hero section with button handler
- **Carousel.js**: 110 lines - Complex carousel with state and timers
- **ProductCard.js**: 30 lines - Reusable product component
- **ProductGrid.js**: 60 lines - Product data and grid layout
- **Concerns.js**: 35 lines - Concerns grid display
- **About.js**: 25 lines - About section with modal
- **Newsletter.js**: 65 lines - Form validation and error handling
- **FAQ.js**: 85 lines - Expandable FAQ with state
- **Modal.js**: 35 lines - Reusable modal popup
- **Footer.js**: 40 lines - Footer with column data
- **App.css**: 1200+ lines - All styling with dark theme and responsive design

**Total: ~1,800 lines of code (components + styles)**

---

## Browser Support

- Chrome 90+
- Firefox 85+
- Safari 14+
- Edge 90+

---

## Future Enhancements

1. Add shopping cart functionality with Context API
2. Implement product filtering and search
3. Add product detail pages with routing (React Router)
4. Connect to real API endpoints
5. Add user authentication
6. Implement checkout flow
7. Add product reviews and ratings

---

## Created by
**Student Name**: [Your Name]
**Date**: February 19, 2026
**Course**: Activity 3 - React Conversion
**Institution**: Fr. Conceicao Rodrigues College of Engineering

