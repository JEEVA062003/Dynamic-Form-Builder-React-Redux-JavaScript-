# Dynamic Form Builder

DEPLOYED PROJECT VISIT - https://dynamic-form-builder-react-redux-ja.vercel.app/


A powerful and intuitive dynamic form builder built with React, Redux, and Material UI. Create, configure, and manage forms with advanced features like field validation, derived fields, and real-time preview.

## 🚀 Features

### Form Builder (/create)
- **Dynamic Field Addition**: Add various field types including Text, Number, Textarea, Select, Radio, Checkbox, and Date
- **Field Configuration**: Configure labels, required status, default values, and validation rules
- **Advanced Validation**: Support for email format, password rules, min/max length, and min/max values
- **Derived Fields**: Create computed fields based on other fields (e.g., Age from Date of Birth)
- **Drag & Drop**: Reorder fields with intuitive drag and drop interface
- **Form Management**: Save forms with custom names and manage form schemas

### Form Preview (/preview)
- **Real-time Rendering**: See exactly how your form appears to end users
- **Live Validation**: Real-time validation with helpful error messages
- **Auto-calculation**: Derived fields update automatically as parent fields change
- **Responsive Design**: Forms look great on all device sizes

### My Forms (/myforms)
- **Form Library**: View all saved forms with creation/update dates
- **Quick Actions**: Preview, edit, or delete forms with one click
- **Form Statistics**: See field counts and types at a glance
- **Smart Navigation**: Seamlessly switch between viewing and editing

## 🛠️ Technology Stack

- **Frontend**: React 18 with JavaScript (ES6+)
- **State Management**: Redux Toolkit for predictable state management
- **UI Framework**: Material UI (MUI) for beautiful, accessible components
- **Date Handling**: Day.js for lightweight date operations
- **Routing**: React Router for seamless navigation
- **Persistence**: localStorage for client-side data storage

## 📁 Project Structure

```
src/
├── components/
│   └── Layout/
│       └── Layout.jsx          # Main app layout with navigation
├── pages/
│   ├── FormBuilder/
│   │   ├── FormBuilder.jsx     # Main form builder page
│   │   └── components/
│   │       ├── FieldTypeSelector.jsx  # Field type selection
│   │       ├── FieldList.jsx          # List of added fields
│   │       └── FieldEditor.jsx        # Field configuration panel
│   ├── FormPreview/
│   │   ├── FormPreview.jsx     # Form preview page
│   │   └── components/
│   │       └── DynamicForm.jsx        # Dynamic form renderer
│   └── MyForms/
│       └── MyForms.jsx         # Saved forms management
├── redux/
│   ├── store.js                # Redux store configuration
│   └── slices/
│       ├── formBuilderSlice.js # Form builder state
│       └── formsSlice.js       # Saved forms state
├── utils/
│   ├── constants.js            # Application constants
│   ├── formValidation.js       # Validation utilities
│   └── derivedFields.js        # Derived field calculations
└── App.jsx                     # Main app component
```

## 🎯 Key Features Explained

### Derived Fields
Create smart fields that automatically calculate values based on other fields:
- **Age Calculation**: Automatically calculate age from date of birth
- **Arithmetic Operations**: Perform calculations using formulas like `value * 2` or `value + 10`
- **Real-time Updates**: Derived fields update instantly when parent fields change

### Advanced Validation
Comprehensive validation system supporting:
- **Required Fields**: Mark fields as mandatory
- **Length Validation**: Set minimum and maximum character limits
- **Format Validation**: Email format validation with regex
- **Password Rules**: Enforce strong password requirements
- **Numeric Ranges**: Set minimum and maximum values for numbers

### Smart Form Management
- **Schema-based Storage**: Only form structure is saved, not user data
- **Version Control**: Track creation and modification dates
- **Bulk Operations**: Manage multiple forms efficiently
- **Data Persistence**: All forms saved to localStorage for offline access

## 🚀 Getting Started

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd dynamic-form-builder
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   Navigate to `http://localhost:5173` to see the application

## 📱 Usage Guide

### Creating a Form
1. Navigate to `/create`
2. Click on field type buttons to add fields
3. Select a field from the list to configure it
4. Set up validation rules, labels, and options
5. Create derived fields by selecting parent fields and formulas
6. Save your form with a descriptive name

### Previewing Forms
1. Go to `/preview` to see your current form
2. Test all validations and interactions
3. Verify derived field calculations work correctly
4. Submit the form to test the complete flow

### Managing Forms
1. Visit `/myforms` to see all saved forms
2. Click "Preview" to test any saved form
3. Click "Edit" to modify form structure
4. Delete forms you no longer need

## 🎨 Design Philosophy

This application follows modern design principles:
- **Clean Architecture**: Modular, reusable components
- **Responsive Design**: Works seamlessly on all devices
- **Intuitive UX**: Clear navigation and helpful feedback
- **Accessibility**: ARIA labels and keyboard navigation support
- **Performance**: Optimized rendering and state management

## 🔧 Customization

The application is built with customization in mind:
- **Theme**: Easily modify colors and typography in the MUI theme
- **Field Types**: Add new field types by extending the constants and components
- **Validation**: Create custom validation rules in the validation utilities
- **Storage**: Replace localStorage with any backend API

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- Material UI team for the excellent component library
- Redux Toolkit team for simplified state management
- React team for the amazing framework
- Day.js team for lightweight date handling

---

Built with ❤️ using React, Redux, and Material UI
