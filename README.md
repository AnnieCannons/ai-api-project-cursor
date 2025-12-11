# **🚀 Interactive Activity: Level Up Your AI Joke Bot Using Cursor**

Welcome! In this activity, you’ll use **Cursor**, an AI-powered coding tool, to improve and extend your **AI Joke & Story Bot** project.
By the end, you will have added new features, refactored code, improved error handling, and built new modules. Remember to always have a critical eye on AI tools and outputs. It will make you a stronger developer and a more productive engineer.

---

## **🎯 Learning Objectives**

By completing this activity, you will:

* Use **Cursor’s AI chat** to generate and modify code
* Use **inline AI edits** to refactor and enhance existing files
* Create **new modules** using AI scaffolding
* Practice **reviewing AI-generated code** for correctness and safety
* Strengthen your ability to write clear prompts and evaluate output

---

# **🧩 Part 1: Get Oriented in Cursor (5–8 minutes)**

1. Download Cursor from https://cursor.com/en-US/download. Skip Free Pro Trial. Opt out of sharing data. Open your **AI Joke & Story Bot** project in Cursor.

2. Explore these Cursor features:

   * **AI Chat Panel** – ask questions, request changes
   * **Edit with AI** – highlight code → “Edit”
   * **/commands** – quick commands like `/refactor`, `/fix`, `/explain`

3. Do not write code yet — just explore.

---

# **🛠️ Part 2: Add a “Pep Talk” Mode Using AI (10–12 minutes)**

You will use Cursor’s AI chat to add a third mode to your bot.

### **Step 1: Ask Cursor to Add a New Mode**

In the AI chat panel, type:

```
Modify my AI joke bot so the user can choose a response mode:
1. Joke
2. Story
3. Pep talk

Add a simple menu and update the prompt so the AI generates a pep talk when selected.
```

### **Step 2: Review the Code**

* Accept only changes that make sense
* Run your bot and test the new mode
* Adjust the prompt to improve the pep talk output

---

# **🔍 Part 3: Improve Error Handling with Inline Edits (8–10 minutes)**

Now you’ll upgrade your user input logic.

### **Step 1: Highlight the user input code**

Use **Edit with AI** and type:

```
Add input validation so the user must choose 1, 2, or 3. If the input is invalid, ask again.
```

### **Step 2: Test Your Changes**

* Try entering incorrect values
* Make sure the bot handles them gracefully
---

# **⚡ Part 4: Create a New “History Logger” Module (12–15 minutes)**

You will use Cursor to create a brand-new file that logs each interaction.

### **Step 1: Ask Cursor to Scaffold a Module**

In the chat panel, type:

```
Create a new file called history.js that exports a function called logInteraction.
It should append the user’s name, mood, selected mode, and AI output to a history.json file.
Make sure it creates the file if it does not exist.
```

### **Step 2: Integrate It**

* Import `logInteraction` in `index.js`
* Call it after generating a response
* Run your bot multiple times and inspect `history.json`

---

# **🔄 Part 5: Stretch Challenges (Optional, 10–15 minutes)**

Choose **one** challenge (or more!) and ask Cursor to help you build it.

### **Challenge Options**

* Add a **fourth mode**: Haiku
* Add **emoji or colored CLI output**
* Add a **character limit** to AI responses
* Add a **developer mode** where the AI explains its reasoning
* Add **unit tests** using Jest or Mocha
* Add a **settings file** that stores user preferences
---

# **🧠 Part 6: Final Reflection (5 minutes)**

Answer these questions before finishing:

1. What was easier using Cursor than doing it yourself?
2. What did Cursor generate that wasn’t correct or needed improvement?
3. What is one thing you learned about writing better prompts?
4. When would you use a tool like Cursor in future projects?

