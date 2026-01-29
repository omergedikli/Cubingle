# YoTimer Project Documentation

## Architecture Overview

YoTimer is built as a client-side web application using vanilla JavaScript, HTML, and CSS. The application follows a modular design pattern with clear separation of concerns.

## Core Components

### Timer Engine
- Handles precise timing functionality
- Supports multiple start methods
- Manages inspection time
- Handles penalties and DNF status

### Scramble Generator
- Generates random-state scrambles for various puzzle types
- Integrates with Twisty.js for visualization
- Supports all WCA puzzles plus additional variants

### Statistics Engine
- Calculates running averages (Ao5, Ao12, Ao100)
- Tracks personal bests
- Generates time distribution analysis
- Creates progress charts using Chart.js

### Session Management
- Maintains separate sessions for each puzzle type
- Handles session CRUD operations
- Implements data persistence using localStorage
- Supports data import/export

### UI Components
- Responsive layout system
- Dark/Light theme support
- Touch-friendly interface
- Interactive charts and visualizations

## Data Structure

### Session Data
```javascript
{
  [puzzleType]: {
    [sessionName]: {
      times: [],
      scrambles: [],
      pb: number
    }
  }
}
```

### Solve Data
```javascript
{
  time: number,
  timestamp: number,
  scramble: string,
  penalty: number,
  isDNF: boolean
}
```

## File Structure

- `index.html` - Main application entry point
- `styles.css` - Global styles and theming
- `scripts.js` - Core application logic
  - Timer functionality
  - Scramble generation
  - Statistics calculation
  - Session management
  - UI interactions

## Technical Decisions

1. **Vanilla JavaScript**
   - No framework dependencies
   - Better performance
   - Easier maintenance
   - Smaller bundle size

2. **Local Storage**
   - Offline functionality
   - No server requirements
   - Instant data access
   - Cross-session persistence

3. **Modular Design**
   - Separate concerns
   - Easy to extend
   - Maintainable codebase
   - Clear component boundaries

4. **External Libraries**
   - Chart.js for statistics visualization
   - Twisty.js for puzzle visualization
   - Font Awesome for icons
   - Minimal external dependencies

## Performance Considerations

- Efficient scramble generation algorithms
- Optimized chart rendering
- Lazy loading of non-critical components
- Efficient DOM manipulation
- Debounced event handlers
- Cached calculations for statistics

## Future Improvements

1. **Technical Enhancements**
   - Service Worker for offline support
   - WebAssembly for scramble generation
   - IndexedDB for larger datasets
   - Web Workers for background calculations

2. **Feature Additions**
   - Cloud sync support
   - Advanced statistics
   - Custom session categories
   - Training modes
   - Algorithm trainer

3. **UI/UX Improvements**
   - Customizable layouts
   - More theme options
   - Accessibility improvements
   - Mobile app wrapper

## Development Guidelines

1. **Code Style**
   - Use ES6+ features
   - Clear function naming
   - Comprehensive comments
   - Consistent formatting

2. **Testing**
   - Unit tests for core functions
   - Integration tests for features
   - Performance benchmarks
   - Cross-browser testing

3. **Documentation**
   - JSDoc comments
   - README updates
   - Change log maintenance
   - API documentation 