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