# Persona Builder

A modern React application for creating detailed user personas with live preview functionality, built with Lightning Design System styling.

## 🚀 Features

- **Live Preview**: Real-time persona card updates as you type
- **Profile Pictures**: Upload images or use URLs with circular display
- **Export Options**: Download personas as PNG images or PDF documents
- **Data Management**: Save and cancel functionality with localStorage
- **Responsive Design**: Works perfectly on desktop, tablet, and mobile
- **Modern UI**: Lightning Design System inspired styling

## 🛠️ Tech Stack

- **React 19** - Modern React with hooks
- **Vite** - Fast build tool and dev server
- **html2canvas** - Image generation for downloads
- **jsPDF** - PDF generation for documents
- **Lightning Design System** - Professional styling

## 📋 Form Fields

- First Name & Last Name
- Age (with validation)
- Gender (Male, Female, Non-binary)
- Role/Job Title
- Goals & Objectives
- Frustrations & Challenges
- Profile Picture (file upload or URL)

## 🎨 Design Features

- **Circular Profile Pictures**: Modern avatar display
- **Rounded Cards**: Soft, professional appearance
- **Color Scheme**: Lightning Design System colors
- **Typography**: Clean, readable fonts
- **Animations**: Smooth transitions and hover effects

## 🚀 Getting Started

### Prerequisites
- Node.js 16+ 
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone https://github.com/YOUR_USERNAME/persona-builder.git
cd persona-builder
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser and visit `http://localhost:5173`

### Build for Production

```bash
npm run build
```

## 📱 Usage

1. **Fill out the form** on the left with persona details
2. **Watch the live preview** update on the right
3. **Upload a profile picture** using the file input or URL
4. **Download your persona** as PNG image or PDF document
5. **Save your work** using the Save button

## 🌐 Live Demo

Visit the live application: [Your Vercel URL will be here]

## 📄 Export Formats

- **PNG Image**: High-resolution persona card image
- **PDF Document**: Professional PDF with all persona details
- **Local Storage**: Save multiple personas in browser

## 🎯 Use Cases

- **UX Research**: Create detailed user personas
- **Product Development**: Understand target users
- **Marketing**: Define customer segments
- **Design Teams**: Share user insights
- **Stakeholder Presentations**: Professional persona documents

## 🔧 Customization

The application uses CSS custom properties for easy theming. Modify colors in `src/App.css`:

```css
:root {
  --primary-color: #16325c;
  --secondary-color: #3e3e3c;
  --accent-color: #1589ee;
}
```

## 📦 Dependencies

- `react` - UI framework
- `react-dom` - DOM rendering
- `html2canvas` - Image generation
- `jspdf` - PDF creation
- `vite` - Build tool

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- Lightning Design System for design inspiration
- Vite team for the excellent build tool
- React team for the amazing framework