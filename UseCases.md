## UC1 StartProgram

**Main flow:** The system loads Users from the user file and Media from the data files, then shows the start menu (UC2 UserHandler).

**Rainy day:**
- The user file does not exist: The system starts with an empty list of Users.
- An error occurs while loading data/content: The system tells the user the content cannot be loaded and ends the program.

---

## UC2 UserHandler

**Main flow:**
1. A prompt is shown with two options: *Login* or *Create user*.
2. If **Login** is selected, the system prompts for a username and a password. If they match a User, the system sets the current user.
3. If **Create user** is selected, the system prompts for a username and a password, creates the User, saves it to the file and shows the main menu (UC3).

**Rainy day:**
- The username is taken, a field is empty, or the username/password is wrong: The system shows a message and prompts again.

---

## UC3 MainMenu

**Main flow:** The system shows the options:
- Search by title (> UC4)
- SearchByCategory (> UC5)
- ShowWatched (> UC6)
- ShowSaved (> UC7)
- LogOut (> UC12)

**Rainy day:**
- Invalid input: The system shows "Invalid choice" and shows the menu again.

---

## UC4 SearchByTitle

**Main flow:** The user types a title. The system shows a numbered list of matching Media, and the user chooses one (> UC8).

**Rainy day:**
- No matches: The system shows "No results found" and returns to the main menu.

---

## UC5 SearchByCategory

**Main flow:** The system shows all Categories, and the user chooses one. The system shows all Media in that Category, and the user chooses one (> UC8).

**Rainy day:**
- The Category is empty: The system shows a message and returns to the list of Categories.

---

## UC6 ShowWatched

**Main flow:** The system shows the current User's watched list, and the user chooses a Media (> UC8).

**Rainy day:**
- The list is empty: The system shows a message and returns to the main menu.

---

## UC7 ShowSaved

**Main flow:** The system shows the current User's saved list, and the user chooses a Media (> UC8).

**Rainy day:**
- The list is empty: The system shows a message and returns to the main menu.

---

## UC8 ChooseMedia

**Main flow:** The system shows the Media details and the options:
- Play (> UC9)
- Save (> UC10)
- Remove (> UC10)
- Back (> UC3)

**Rainy day:**
- Invalid number: The system shows "Invalid choice" and prompts again.

---

## UC9 PlayMedia

**Main flow:** The system shows "Title is now playing..." and adds the Media to the watched list.

**Rainy day:**
- The Media is a series: The system shows the list of episodes, and the user chooses one to play.
- The Media is not found: The system shows "Media not found" and returns to the Media details (UC8).

---

## UC10 MediaSaveHandler

**Main flow:** Based on user input, the system either:
- adds the Media to the saved list and confirms with a message, or
- removes the Media from the saved list and confirms with a message.

**Rainy day:**
- The Media is already on the list: The system shows a message, and nothing is added.
- The Media is not on the list: The system shows a message, and nothing is removed.

---

## UC12 Logout

**Main flow:** The system stores the User data and closes the program.

**Rainy day:**
- The data could not be saved: The system tells the user that the data was not saved.