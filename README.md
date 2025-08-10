# React + Redux Form Builder

A powerful, dynamic form builder application built with React, TypeScript, Redux Toolkit, and Material-UI. Create, customize, and preview forms with advanced features like derived fields, validation rules, and drag-and-drop reordering.

## 🚀 Live Demo

[View Live Application](https://deluxe-sable-0d8a90.netlify.app)

## ✨ Features

### Form Builder (/create)
- **Dynamic Field Types**: Text, Number, Textarea, Select, Radio, Checkbox, Date
- **Advanced Configuration**: Labels, required flags, default values, validation rules
- **Derived Fields**: Compute values based on parent fields with custom formulas
- **Drag & Drop**: Reorder fields with intuitive drag-and-drop interface
- **Validation Rules**: Required, min/max length, email format, password complexity
- **Form Persistence**: Save complete form schemas to localStorage

### Form Preview (/preview)
- **Real-time Preview**: See exactly how end users will interact with your form
- **Live Validation**: Instant feedback with error messages
- **Derived Field Updates**: Auto-calculation as parent fields change
- **Form Submission**: Test complete form workflow

### My Forms (/myforms)
- **Form Management**: View all saved forms with creation dates
- **Quick Actions**: Edit, preview, or delete forms
- **Form Statistics**: Field counts and derived field indicators

## 🛠️ Technology Stack

- **Frontend**: React 18 with TypeScript
- **State Management**: Redux Toolkit
- **UI Framework**: Material-UI (MUI) v5
- **Styling**: Emotion (CSS-in-JS)
- **Drag & Drop**: react-beautiful-dnd
- **Routing**: React Router v6
- **Build Tool**: Vite
- **Deployment**: Netlify

## 🏗️ Architecture

### State Management
- **Redux Toolkit**: Centralized state with createSlice
- **Type Safety**: Full TypeScript integration
- **Immutable Updates**: Immer-powered state mutations

### Component Structure
```
src/
├── components/          # Reusable UI components
│   ├── Layout.tsx      # App layout with navigation
│   ├── FieldEditor.tsx # Field configuration modal
│   └── FormFieldRenderer.tsx # Dynamic field rendering
├── pages/              # Route components
│   ├── FormBuilder.tsx # Form creation interface
│   ├── FormPreview.tsx # Form preview and testing
│   └── MyForms.tsx     # Saved forms management
├── store/              # Redux store configuration
│   ├── index.ts        # Store setup
│   └── formBuilderSlice.ts # Form builder state slice
├── hooks/              # Custom React hooks
│   ├── redux.ts        # Typed Redux hooks
│   └── useFormValidation.ts # Form validation logic
└── types/              # TypeScript type definitions
    └── form.ts         # Form-related types
```

## 🚀 Getting Started

### Prerequisites
- Node.js 16+ 
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/react-form-builder.git
   cd react-form-builder
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   Navigate to `http://localhost:5173`

### Build for Production

```bash
npm run build
```

The built files will be in the `dist/` directory.

## 📋 Usage Guide

### Creating a Form

1. Navigate to `/create`
2. Click "Add Field" to add form fields
3. Configure each field:
   - Set label and type
   - Add validation rules
   - Configure as derived field if needed
4. Drag fields to reorder
5. Save form with a descriptive name

### Derived Fields

Derived fields automatically calculate values based on other fields:

- **Age Calculation**: Use formula `age` with a date field as parent
- **Mathematical Operations**: Use formulas like `parent1 + parent2` or `parent1 * parent2`
- **Real-time Updates**: Values update automatically when parent fields change

### Validation Rules

- **Required**: Field must have a value
- **Min/Max Length**: Text length constraints
- **Email**: Valid email format validation
- **Password**: Minimum 8 characters with at least one number

## 🎨 Design Features

- **Modern UI**: Clean, professional Material-UI design
- **Responsive**: Works seamlessly on desktop, tablet, and mobile
- **Intuitive UX**: Drag-and-drop, hover states, and smooth animations
- **Accessibility**: ARIA labels and keyboard navigation support
- **Visual Feedback**: Color-coded field types and status indicators

## 🔧 Configuration

### Environment Variables

No environment variables required - the app uses localStorage for persistence.

### Customization

- **Theme**: Modify `src/App.tsx` to customize Material-UI theme
- **Validation**: Extend `src/hooks/useFormValidation.ts` for custom rules
- **Field Types**: Add new field types in `src/types/form.ts` and components

## 📦 Deployment

### Netlify (Recommended)

1. Build the project: `npm run build`
2. Deploy the `dist/` folder to Netlify
3. Configure redirects for SPA routing

### Other Platforms

The app is a static SPA and can be deployed to:
- Vercel
- GitHub Pages
- AWS S3 + CloudFront
- Any static hosting service

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit changes: `git commit -m 'Add amazing feature'`
4. Push to branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Material-UI team for the excellent component library
- Redux Toolkit for simplified state management
- React Beautiful DND for drag-and-drop functionality
- Vite for fast development experience

## 📞 Support

If you have any questions or need help, please:
- Open an issue on GitHub
- Check the documentation
- Review the live demo for examples

---

Built with ❤️ using React, TypeScript, and Material-UI