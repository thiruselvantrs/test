# Acer EMEA ePIB Dashboard

A professional HR dashboard template inspired by Acer's brand identity, featuring the signature Acer green color scheme (#86BC25).

## 📁 File Structure

```
acer-dashboard/
├── index.html              # Main HTML file
├── css/
│   └── styles.css         # Custom styles with Acer green theme
├── js/
│   ├── app.js             # Main application logic
│   ├── charts.js          # Chart configurations
│   └── tailwind.config.js # Tailwind CSS configuration
└── README.md              # This file
```

## 🚀 Quick Start

1. **Extract all files** to your web server or local directory
2. **Open `index.html`** in your web browser
3. That's it! No build process or installation required.

## ✨ Features

### Design & UI
- **Acer Brand Identity**: Official Acer green (#86BC25) color scheme
- **Fully Responsive**: Optimized for desktop, tablet, and mobile devices
- **Modern Layout**: Clean, professional dashboard interface
- **Smooth Animations**: Polished interactions and transitions

### Components
- **Collapsible Sidebar**: Full navigation menu with hierarchical structure
- **Header Bar**: Search, theme toggle, and notifications
- **Metric Cards**: Key performance indicators with icons
- **Interactive Charts**: 
  - Bar Chart: Quarterly Target vs Actual
  - Pie Chart: Incentive Distribution
  - Donut Charts: Employee completion and target metrics
- **Period Filters**: Q1, Q2, Q3, Q4, and All quarters
- **Workspace Selector**: HR Global workspace view

### Functionality
- **Mobile Responsive**: Collapsible sidebar for mobile devices
- **Theme Toggle**: Light/dark mode support
- **Search Bar**: Global search functionality
- **Notifications**: Toast notification system
- **Period Filtering**: Quarter-based data filtering

## 🎨 Color Palette

### Primary Colors
- **Acer Green**: `#86BC25` - Main brand color
- **Acer Green Dark**: `#75A520` - Hover states
- **Acer Green Light**: `#9FD035` - Accents

### Chart Colors
- Blue: `#4169E1`
- Red: `#EF4444`
- Orange: `#F59E0B`
- Teal: `#14B8A6`
- Gray: `#94A3B8`

## 🔧 Customization

### Update Brand Colors
Edit `js/tailwind.config.js` to change the color scheme:
```javascript
colors: {
    'acer-green': {
        DEFAULT: '#86BC25',
        // ... other shades
    }
}
```

### Modify Charts
Update chart data in `js/charts.js`:
```javascript
// Example: Update bar chart data
series: [
    {
        name: 'Target',
        data: [22500, 22500, 22500, 22500, 22500, 22500]
    },
    {
        name: 'Actual',
        data: [20000, 21000, 23000, 24000, 22500, 23500]
    }
]
```

### Add Custom Styles
Add your custom CSS in `css/styles.css`.

### Modify Navigation
Edit the sidebar navigation in `index.html` within the `<nav>` section.

## 📦 External Dependencies

The dashboard uses CDN links for:
- **Tailwind CSS**: v3.x - Utility-first CSS framework
- **ApexCharts**: Latest - Interactive charting library
- **Google Fonts**: Inter font family

All dependencies load automatically - no installation needed!

## 🌐 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📱 Responsive Breakpoints

- **Mobile**: < 640px
- **Tablet**: 640px - 1024px
- **Desktop**: > 1024px
- **Large Desktop**: > 1280px

## 🎯 Key Metrics Display

The dashboard displays:
1. **Total Incentive**: $24,600 of $25,000 possible
2. **Avg Achievement**: 102.3% across all quarters
3. **Performance Level**: Excellent based on quarterly achievement
4. **Employee Completion**: 84% job profile assigned

## 📊 Chart Types

### Bar Chart - Quarterly Performance
Shows target vs actual performance across quarters with:
- Gray bars for targets
- Green bars for actual achievements
- Quarterly comparison view

### Pie Chart - Regional Distribution
Displays incentive distribution across:
- North America (45%)
- South America (20%)
- Europe (18%)
- Asia Pacific (17%)

### Donut Charts
Two small donut charts for:
- Employee completion percentage
- Target set percentage

## 💡 Usage Tips

### Mobile Navigation
- Tap the hamburger menu (≡) to open the sidebar
- Tap outside or press ESC to close
- Sidebar auto-closes when switching to desktop view

### Period Filtering
- Click Q1, Q2, Q3, Q4, or All to filter data
- Active period is highlighted in Acer green
- Toast notification confirms selection

### Theme Toggle
- Click the sun icon to toggle between light and dark modes
- Theme preference is saved to localStorage
- Charts automatically adapt to theme changes

## 🔄 Data Updates

To connect real data:

1. **Replace static chart data** in `js/charts.js`
2. **Add API endpoints** in `js/app.js`
3. **Implement data fetching** functions
4. **Update charts** using the global `dashboardCharts` object

Example:
```javascript
// Update chart data
window.dashboardCharts.barChart.updateSeries([{
    name: 'Target',
    data: newTargetData
}, {
    name: 'Actual',
    data: newActualData
}]);
```

## 🛠️ Development

### File Organization
- **HTML**: Main structure in `index.html`
- **Styles**: Custom CSS in `css/styles.css`
- **JavaScript**: 
  - App logic in `js/app.js`
  - Chart configs in `js/charts.js`
  - Tailwind config in `js/tailwind.config.js`

### Best Practices
- Keep the Acer green theme consistent
- Test on multiple devices and browsers
- Maintain semantic HTML structure
- Follow accessibility guidelines
- Optimize images and assets

## 📄 License

This is a template dashboard. Customize freely for your projects.

## 🤝 Support

For issues or questions:
- Tailwind CSS: https://tailwindcss.com/docs
- ApexCharts: https://apexcharts.com/docs
- Web Development: https://developer.mozilla.org

---

**Acer EMEA ePIB Dashboard** | Professional HR Analytics Platform
**Theme**: Acer Green (#86BC25) | **Framework**: Tailwind CSS | **Charts**: ApexCharts

*Ready to deploy - Just extract and open!*
