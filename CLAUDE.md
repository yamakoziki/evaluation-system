# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a client-side employee evaluation system built with vanilla HTML, CSS, and JavaScript. The system supports multiple languages (English, Japanese, French) and provides comprehensive employee performance assessments across 8 key criteria.

## Development Commands

```bash
# Start development server (Python)
npm start
# or
python -m http.server 8000

# Alternative Node.js server
npm run serve

# Preview latest version
npm run preview

# Build (no build process - static files)
npm run build

# Test (no tests configured)
npm run test

# Lint (no linting configured)
npm run lint
```

## Architecture

### File Structure
```
evaluation-system/
├── versions/v21/index.html          # Latest English version (v2.1)
├── languages/
│   ├── japanese/index.html          # Japanese translation
│   └── french/index.html            # French translation
├── data/
│   ├── sample-data.json             # Sample evaluations and configuration
│   └── templates/                   # Template files
└── docs/                            # Detailed technical documentation
```

### Technical Stack
- **Frontend**: Vanilla HTML5, CSS3, JavaScript (ES6+)
- **No frameworks**: Self-contained single-page applications
- **No build process**: Direct HTML files with embedded CSS/JS
- **No external dependencies**: All resources embedded

### Key Features
- **Multi-language support**: Complete translations for Japanese and French
- **Responsive design**: Mobile-first approach with CSS Grid/Flexbox
- **Client-side only**: No server-side processing or data persistence
- **Accessibility**: WCAG 2.1 AA compliant

## Core Components

### Evaluation Criteria (8 categories)
1. Job Performance & Results
2. Teamwork & Collaboration  
3. Leadership & Initiative
4. Innovation & Creativity
5. Communication Skills
6. Reliability & Accountability
7. Adaptability & Learning
8. Technical/Professional Skills

### Performance Levels
- Outstanding (90-100): Green (#28a745)
- Excellent (80-89): Blue (#17a2b8)
- Good (70-79): Yellow (#ffc107)
- Needs Improvement (60-69): Orange (#fd7e14)
- Unsatisfactory (0-59): Red (#dc3545)

### Data Structure
- **Sample data**: Located in `data/sample-data.json`
- **Evaluation object**: Contains employee info, scores, and feedback
- **No persistence**: All data processing is client-side only

## Development Guidelines

### Language Versions
- **English (v2.1)**: `versions/v21/index.html` - Latest features
- **Japanese**: `languages/japanese/index.html` - Full translation
- **French**: `languages/french/index.html` - Full translation

### Code Conventions
- **Self-contained files**: Each HTML file includes all CSS and JavaScript
- **No external dependencies**: Keep everything embedded
- **Responsive design**: Test on mobile, tablet, and desktop
- **Browser compatibility**: Support Chrome 80+, Firefox 75+, Safari 13+, Edge 80+

### Adding New Features
1. Update all language versions consistently
2. Modify sample data if needed
3. Test across all supported browsers
4. Ensure accessibility compliance
5. Update documentation if architecture changes

### Localization
- **Date formats**: Use locale-specific formatting
- **Cultural adaptations**: Adapt department names and terminology
- **Translation quality**: Ensure professional terminology

## Browser Support

- ✅ Chrome 80+
- ✅ Firefox 75+  
- ✅ Safari 13+
- ✅ Edge 80+
- ❌ Internet Explorer (ES6+ features not supported)

## Testing

- **Manual testing**: Open HTML files directly in browsers
- **Responsive testing**: Test on different screen sizes
- **Accessibility testing**: Use screen readers and keyboard navigation
- **Multi-language testing**: Verify translations with native speakers

## Security

- **Client-side only**: No server-side processing
- **No data collection**: No external requests or tracking
- **XSS prevention**: All user input displayed as text
- **Privacy-first**: Local processing only