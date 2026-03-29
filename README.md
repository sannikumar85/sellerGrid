# SellerGrid - Review Analytics Dashboard

A modern, clean, and responsive dashboard UI for ecommerce brand owners to analyze and manage customer reviews from multiple platforms.

![Dashboard Preview](https://img.shields.io/badge/Status-Live-success)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)

---

## 📋 Problem Statement

Ecommerce Brand Owners receive **thousands of customer reviews** every month from multiple platforms like:
- Amazon
- Flipkart
- Myntra
- Meesho

**Challenge:** They need a simple, intuitive dashboard to efficiently analyze and understand these reviews to improve products and customer satisfaction.

---

## 🎯 Solution

**SellerGrid** provides a comprehensive dashboard that helps visualize and manage reviews with:
- **Real-time sentiment analysis**
- **Platform-wise review distribution**
- **AI-powered insights**
- **Advanced filtering capabilities**
- **Trend tracking and analytics**

---

## ✨ Key Features

### 1. **Summary Cards Dashboard**
- 📊 **Total Reviews** - Complete overview with trend indicators
- 👍 **Positive Reviews** - Track customer satisfaction (65% avg)
- 👎 **Negative Reviews** - Identify pain points (20% avg)
- ➡️ **Neutral Reviews** - Understand moderate feedback (15% avg)

### 2. **Sentiment Analysis**
- Visual bar chart showing sentiment distribution
- AI-powered analysis of review content
- Color-coded sentiment tags (Green/Red/Yellow)
- Real-time sentiment tracking

### 3. **Platform-wise Analytics**
- **Amazon** - 45% of reviews (5,781 reviews)
- **Flipkart** - 30% of reviews (3,854 reviews)
- **Myntra** - 15% of reviews (1,927 reviews)
- **Meesho** - 10% of reviews (1,285 reviews)

### 4. **Review Management**
- ⭐ Star ratings display (1-5 stars)
- 👤 User information with avatars
- 🏷️ Platform-specific tags
- 📅 Timestamp tracking
- 💬 Reply and Flag actions

### 5. **Advanced Filters**
Filter reviews by:
- **Platform** - Select specific marketplace
- **Rating** - Filter by 1-5 star ratings
- **Sentiment** - Positive/Negative/Neutral
- **Date Range** - Last 7/30/90 days, Year, All Time

### 6. **AI-Powered Insights**
- 🔥 **Trending Keywords** - "late delivery", "good quality", etc.
- 📈 **Hot Topics** - Red-tagged urgent issues
- 🌟 **Positive Trends** - Green-tagged improvements
- 🤖 **AI Summary** - Automated analysis and recommendations

### 7. **User Interface Elements**
- 🔍 Global search functionality
- 🔔 Real-time notifications
- 👤 User profile management
- 📱 Fully responsive design
- 🎨 Modern card-based layout

---

## 🎨 Design Features

### Modern UI/UX
- **Clean & Minimalist** - Focus on data, not clutter
- **Card-based Layout** - Information organized in digestible chunks
- **Soft Color Palette** - Easy on the eyes for long usage
- **Smooth Transitions** - Hover effects and animations
- **Professional Typography** - Segoe UI font family

### Color Coding
| Element | Color | Purpose |
|---------|-------|---------|
| Positive | Green (#10b981) | Customer satisfaction |
| Negative | Red (#ef4444) | Issues requiring attention |
| Neutral | Yellow (#f59e0b) | Moderate feedback |
| Primary | Indigo (#6366f1) | Brand identity |

### Responsive Design
- ✅ Desktop (1920px+)
- ✅ Laptop (1400px+)
- ✅ Tablet (992px+)
- ✅ Mobile (768px+)

---

## 🛠️ Technical Stack

### Technologies Used
- **HTML5** - Semantic markup
- **CSS3** - Modern styling with:
  - CSS Variables for theming
  - Flexbox for flexible layouts
  - CSS Grid for complex layouts
  - Transitions & animations

### Technical Highlights
- ✅ **Zero Dependencies** - No external libraries
- ✅ **Single File** - Complete solution in one HTML file
- ✅ **Internal CSS** - No external stylesheets needed
- ✅ **No JavaScript** - Pure HTML+CSS implementation
- ✅ **Fast Loading** - Optimized for performance
- ✅ **Cross-browser Compatible** - Works on all modern browsers

---

## 📂 Project Structure

```
sellergrid/
│
├── index.html          # Main dashboard file (complete UI)
├── README.md           # Project documentation (this file)
└── .git/               # Git repository
```

---

## 🚀 Getting Started

### Prerequisites
- Any modern web browser (Chrome, Firefox, Safari, Edge)
- No additional software required

### Installation & Usage

1. **Clone the repository**
   ```bash
   git clone https://github.com/sannikumar85/sellerGrid.git
   cd sellerGrid
   ```

2. **Open the dashboard**
   - Double-click `index.html`, or
   - Right-click → Open with Browser, or
   - Use a local server:
     ```bash
     # Python
     python -m http.server 8000

     # Node.js
     npx serve
     ```

3. **Access the dashboard**
   - Direct: Open `index.html` in browser
   - Server: Navigate to `http://localhost:8000`

---

## 📊 Dashboard Components

### Sidebar Navigation
- Dashboard (Active)
- Reviews (248 new)
- Sentiment Analysis
- Platforms
- Settings
- Notifications
- Help Center
- Upgrade to Pro

### Header Bar
- Page title & breadcrumbs
- Global search box
- Notification bell (with badge)
- Settings icon
- User profile dropdown

### Main Content Area
1. **Overview Section** - Summary cards with trends
2. **Charts Section** - Sentiment & Platform analytics
3. **Reviews Section** - Recent review list (5 shown)
4. **Filters Sidebar** - Advanced filtering options
5. **Insights Panel** - Keywords & AI summary

---

## 🎯 Use Cases

### For Brand Owners
- 📈 Track overall review sentiment trends
- 🔍 Identify common customer complaints
- ⚡ Quick response to negative reviews
- 📊 Platform performance comparison
- 💡 Data-driven product improvements

### For Customer Support Teams
- 🎯 Prioritize urgent negative reviews
- 📋 Filter reviews by platform
- 💬 Quick reply functionality
- 🚩 Flag inappropriate content

### For Product Managers
- 📊 Analyze sentiment distribution
- 🔑 Extract trending keywords
- 📈 Track improvement over time
- 🤖 Leverage AI insights for decisions

---

## 📈 Sample Data Included

The dashboard includes **5 sample reviews** demonstrating:
- ✅ 5-star positive review (Amazon)
- ❌ 2-star negative review (Flipkart)
- ➡️ 3-star neutral review (Myntra)
- ✅ 4-star positive review (Meesho)
- ❌ 1-star negative review (Amazon)

**Total Statistics:**
- 12,847 Total Reviews
- 8,350 Positive (65%)
- 2,569 Negative (20%)
- 1,928 Neutral (15%)

---

## 🎨 Customization

### Changing Colors
Edit CSS variables in the `:root` section (lines 9-35):
```css
:root {
    --primary-color: #6366f1;     /* Main brand color */
    --success-color: #10b981;     /* Positive reviews */
    --danger-color: #ef4444;      /* Negative reviews */
    --warning-color: #f59e0b;     /* Neutral reviews */
}
```

### Adding More Platforms
1. Locate the `.platform-chart` section
2. Copy a `.platform-item` block
3. Update platform name, logo, and colors
4. Adjust the review count and percentage

### Modifying Layout
- **Sidebar Width:** Change `--sidebar-width` variable
- **Header Height:** Change `--header-height` variable
- **Card Spacing:** Adjust `gap` values in grid layouts
- **Border Radius:** Modify `--radius-*` variables

---

## 🔒 Security Features

- ✅ No external API calls
- ✅ No data collection
- ✅ Client-side only
- ✅ No cookies or tracking
- ✅ Static HTML/CSS (no backend)

---

## 🚀 Future Enhancements

### Planned Features
- [ ] JavaScript interactivity for filters
- [ ] Export reviews to CSV/PDF
- [ ] Dark mode toggle
- [ ] Real API integration
- [ ] Email notifications
- [ ] Multi-language support
- [ ] Advanced analytics charts
- [ ] Custom date range picker
- [ ] Bulk action capabilities
- [ ] Review response templates

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

---

## 👨‍💻 Author

**Sannikumar**
- GitHub: [@sannikumar85](https://github.com/sannikumar85)
- Repository: [sellerGrid](https://github.com/sannikumar85/sellerGrid)

---

## 🙏 Acknowledgments

- Design inspired by modern SaaS dashboards
- Color palette based on Tailwind CSS
- Icons using Unicode characters
- Typography using system fonts for best performance

---

## 📞 Support

For issues, questions, or suggestions:
- 🐛 [Open an Issue](https://github.com/sannikumar85/sellerGrid/issues)
- 💬 [Start a Discussion](https://github.com/sannikumar85/sellerGrid/discussions)
- 📧 Contact via GitHub profile

---

## ⭐ Show Your Support

If you find this project helpful, please consider giving it a ⭐ star on GitHub!

---

**Built with ❤️ for Ecommerce Brand Owners**

*Last Updated: March 30, 2026*
