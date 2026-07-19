# 🔐 Personal Password Manager

A simple command-line Password Manager built with Python. This application allows users to save passwords for different websites, view saved passwords, and generate secure random passwords.

## ✨ Features

- 💾 Save passwords for different websites
- 📋 View all saved passwords
- 🔑 Generate random secure passwords
- 📁 Store passwords in a local text file (`passwords.txt`)
- 🚀 Easy-to-use menu-driven interface

## 📂 Project Structure

```
Password-Manager/
│── password_manager.py
│── passwords.txt        # Automatically created after saving passwords
│── README.md
```

## 🛠️ Technologies Used

- Python 3
- Random Module
- String Module
- File Handling

## ▶️ How to Run

1. Clone the repository

```bash
git clone https://github.com/your-username/password-manager.git
```

2. Navigate to the project folder

```bash
cd password-manager
```

3. Run the program

```bash
python password_manager.py
```

## 📸 Menu

```
-----PERSONAL PASSWORD MANAGER-----

1. Save Password
2. View Password
3. Generate Password
4. Exit
```

## 🔑 Password Generator

The application generates an **8-character** random password using:

- Uppercase letters (A-Z)
- Lowercase letters (a-z)
- Numbers (0-9)
- Special characters (`! @ # $ % &`)

## 💾 Data Storage

Saved passwords are stored locally in a file named:

```
passwords.txt
```

Each password is saved in the following format:

```
website:password
```

Example:

```
google.com:abc@1234
github.com:MyPass#98
```

## 📌 Future Improvements

- Encrypt stored passwords
- Search password by website
- Delete saved passwords
- Update existing passwords
- Password strength checker
- Copy password to clipboard
- Master password authentication
- GUI version using Tkinter or CustomTkinter

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a new branch
3. Commit your changes
4. Push the branch
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License.

---

⭐ If you found this project useful, consider giving it a star on GitHub!
