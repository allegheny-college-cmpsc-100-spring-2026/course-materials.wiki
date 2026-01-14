# Overview

This guide was prepared by Allegheny's ACM student chapter and is designed to set up the essential tools for the course. Today, it includes:

1. **Discord** - Communication
2. **GitHub** - Version Control  
3. **VS Code** - Code Editor

<!-- Commented out for now:
4. **Python** - Programming Language
5. **Raspberry Pi Pico Extension** - Hardware
6. **AI Tools** - Development Assistance
-->

# 1. Discord Setup

## Download and Create Account

- Download Discord: [discord.com](https://discord.com/)
- Create your account for **free**
- Use personal or school email
  - **Note**: You'll lose Allegheny email access after graduation
- Make sure your display name is your full name

## Join Discord Servers

**CIS Department Discord:**

- Join here: [discord.gg/tWa2BwXqSp](https://discord.gg/tWa2BwXqSp)
- **Primary course communication channel**

**ACM Discord Server (optional):**

- Join here: [discord.gg/4gm2jumuEd](https://discord.gg/4gm2jumuEd)
- Get notified of events
- **Tip**: Attend 3 ACM events → eligible for membership!

# 2. GitHub Setup

## Create Your Free Account

- Sign up: [github.com/signup](https://github.com/signup)
- **Essential for:**
  - Accessing class repositories
  - Submitting your work for grading
  - Version control

## Set Up Your GitHub Profile

**Complete your profile for better collaboration:**

1. **Add a profile picture**
   - Click on your avatar in the top-right corner
   - Select "Settings"
   - Upload a clear photo of yourself

2. **Add your name and bio**
   - Go to "Public profile" section
   - Add your full name (first and last)
   - Write a brief bio (e.g., "Computer Science student at Allegheny College")

3. **Add your location and email**
   - Location: "Meadville, PA" (or your hometown)
   - Email: Use your preferred contact email

4. **Set up your README**
   - Consider creating a profile README to showcase your work
   - Optional but recommended for building your professional presence

# 3. VS Code Setup

## Download VS Code

**All Platforms:** [code.visualstudio.com/download](https://code.visualstudio.com/download)

**Beginner Setup Guide:**  
For Reference: [VS Code Team Tutorial](https://www.youtube.com/watch?v=B-s71n0dHUk)
- Official tutorial from VS Code team
- Beginner-friendly
- Highly efficient for learning

## Opening the Integrated Terminal

Once VS Code is installed, you can access the terminal:

- **Windows/Linux:** `Ctrl + ` (backtick)`
- **macOS:** `control + ` (backtick)`
- **Menu:** View → Terminal

This integrated terminal will be used for all command-line operations in the following sections.

## Set up your SSH Keys

SSH keys provide secure authentication for Git operations and server access. **Use VS Code's integrated terminal for all these commands.**

## Generate the SSH Key Pair:

1. **Open VS Code's integrated terminal**
2. **Run the SSH key generation command:**

```bash
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

- Press Enter to accept the default file location
- Enter a passphrase when prompted (you will need to enter it each time you send your work to GitHub, press Enter twice if you don't want to create passphrase)

## Add the Public Key to GitHub:

1. **Copy your public key from VS Code's terminal:**
   ```bash
   cat ~/.ssh/id_rsa.pub
   ```

2. **Add to GitHub:**
   - Go to GitHub Settings → SSH and GPG keys
   - Click "New SSH key"
   - Paste your public key
   - Give it a descriptive title (e.g., "HP Machine")

3. **Test the connection from VS Code's terminal:**
   ```bash
   ssh -T git@github.com
   ```
   
   You should see a message similar to: "You've successfully authenticated..."