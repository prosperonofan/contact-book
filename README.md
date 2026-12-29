# contact book

A simple command-line contact management application built with Python. It allows users to store, search, edit, delete and view contact information through an interactive menu.

## Features

- Add new contacts.
- Search for contacts by name.
- Edit existing contact information.
- Delete contacts.
- View all saved contacts.
- Simple menu-driven interface.

## Contact Information

Each contact contains:
- Name
- Phone number
- Email address

## Requirements

- Python 3.x
- No third-party libraries required.

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/prosperonofan/contact-book.git
```

### 2. Navigate into the project directory

```bash
cd contact-book
```

### 3. Run the application

```bash
python contact_book.py
```

## How to Use

After launching the program, an interactive menu appears:

1. Add contact
2. Search contact
3. Edit contact
4. Delete contact
5. View all contacts
6. Exit

Enter the corresponding number to perform an operation.

## Screenshots

### Screenshot 1
![Contact Book](screenshot/contact-book.png)

### Screenshot 2
![Contact Book](screenshot/contact-book-1.png)

### Screenshot 3
![Contact Book](screenshot/contact-book-2.png)

### Screenshot 4
![Contact Book](screenshot/contact-book-3.png)

## Data Storage

The application uses JSON-based file storage to preserve contact information between sessions.

- Contacts are loaded automatically from `contacts.json` when the application starts.
- New contacts and modifications are saved to the JSON file.
- Existing contacts remain available when the application is restarted.

The `contacts.json` file is created automatically when the application saves contacts for the first time.
## Author

Onofan Prosper Ude
