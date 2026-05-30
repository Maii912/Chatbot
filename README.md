## 🤖 Simple Rule-Based Chatbot
📌 Description

This is a simple rule-based chatbot built using Python.
It responds to predefined user inputs such as greetings, exit commands, user name handling, and basic questions.
The chatbot runs in a continuous loop until the user decides to exit.

## 🚀 Features
Responds to greetings (hello, hi, hey)
Handles exit commands (bye, goodbye, exit)
Remembers user’s name
Answers simple questions like:
"what is my name"
"how are you"
Uses random responses for more natural interaction
Runs in an infinite loop until exit
## 🧠 Concepts Used
if / elif / else conditions
loops (while True)
lists and dictionaries
string manipulation (split(), lower())
basic state/memory using variables
random module for varied responses
## 📂 Code Structure
greetings → list of greeting words
exit_words → list of exit commands
responses → dictionary of chatbot replies
user_name → stores user’s name
chatbot_response() → main logic function
while True loop → keeps chatbot running
## ▶️ How to Run
python chatbot.py
## 💬 Example Conversation
You: hello
Bot: Hi there!

You: how are you
Bot: I'm doing great!

You: my name is mai
Bot: Nice to meet you mai!

You: what is my name
Bot: Your name is mai.

You: bye
Bot: Goodbye!
