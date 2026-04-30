# Expense Tracker Pro

A modern, responsive expense tracking application built with vanilla JavaScript, HTML, and CSS. Track your income and expenses, categorize transactions, and manage your finances with an intuitive dark mode interface.

## Features

- **Transaction Management**: Add, edit, and delete income and expense transactions
- **Categorization**: Organize transactions into categories like Food, Travel, Shopping, Bills, Salary, Health, Education, Entertainment, and Other
- **Financial Overview**: Real-time balance calculation with separate income and expense tracking
- **Search & Filter**: Find transactions by title, category, or type (income/expense)
- **Dark Mode**: Toggle between light and dark themes for comfortable viewing
- **Data Persistence**: All data is saved locally in your browser using localStorage
- **Responsive Design**: Works seamlessly on desktop and mobile devices
- **Date Tracking**: Record transaction dates for better financial planning

## Technologies Used

- **HTML5**: Semantic markup and structure
- **CSS3**: Custom properties (CSS variables), Flexbox, Grid, and responsive design
- **JavaScript (ES6+)**: DOM manipulation, event handling, and localStorage API

## Installation & Setup

No installation required! This is a client-side web application.

1. Clone or download this repository
2. Open `index.html` in your web browser
3. Start tracking your expenses!

## Usage

### Adding a Transaction
1. Fill in the transaction details:
   - **Title**: Description of the transaction (e.g., "Grocery shopping")
   - **Amount**: The monetary value
   - **Type**: Select "Income" or "Expense"
   - **Category**: Choose from predefined categories
   - **Date**: Select the transaction date
2. Click "Save Transaction"

### Editing a Transaction
1. Click the "Edit" button next to any transaction in the history
2. Modify the details in the form
3. Click "Save Transaction"

### Deleting a Transaction
1. Click the "Delete" button next to the transaction you want to remove

### Searching and Filtering
- Use the search box to find transactions by title
- Filter by category using the category dropdown
- Filter by type (income/expense) using the type dropdown

### Dark Mode
- Click the moon/sun icon in the top-right corner to toggle between light and dark themes
- Your preference is automatically saved

## Browser Support

Works in all modern browsers that support:
- ES6+ JavaScript features
- CSS Custom Properties (CSS Variables)
- localStorage API

## Data Storage

All transaction data is stored locally in your browser using the localStorage API. Your data will persist between sessions but will be cleared if you clear your browser data.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is open source and available under the [MIT License](LICENSE).

## Screenshots

### Light Mode
![Light Mode](screenshots/light-mode.png)

### Dark Mode
![Dark Mode](screenshots/dark-mode.png)

*Note: Screenshots would be added to a `screenshots/` folder in the repository.*