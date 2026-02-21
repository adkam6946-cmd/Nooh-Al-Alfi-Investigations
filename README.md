# Nooh Al Alfi Investigations

A professional interactive detective investigation game. Work alongside Detective Nooh Al Alfi to solve complex criminal cases through evidence collection, suspect interrogation, and careful deduction.

## Features

- **3 Full Cases**: The Apartment Murder (Easy), The Missing Businessman (Medium), The Final Witness (Hard)
- **Player System**: XP, levels, ranks (Beginner → Legendary Detective)
- **Evidence System**: 6-12 evidence items per case, including hidden and misleading evidence
- **Interrogation**: Question suspects with branching dialogue based on evidence discovered
- **Multiple Endings**: Correct, wrong, partial, and secret endings
- **Auto-Save**: Progress saved locally; sync with Firebase when signed in
- **Dark Mystery Theme**: Professional UI with neon accents

## Tech Stack

- React 18 + Vite
- Tailwind CSS
- Framer Motion
- Firebase (Auth + Firestore)

## Setup

1. Install dependencies:
   ```bash
   npm install
   ```

2. (Optional) Configure Firebase:
   - Create a Firebase project at [console.firebase.google.com](https://console.firebase.google.com)
   - Enable Authentication (Email/Password)
   - Create a Firestore database
   - Copy `.env.example` to `.env` and add your Firebase config

3. Run the dev server:
   ```bash
   npm run dev
   ```

4. Build for production:
   ```bash
   npm run build
   ```

## How to Play

1. **Select a Case** - Choose from available cases
2. **Investigate the Crime Scene** - Click on objects to discover evidence
3. **Make Choices** - In the Case File, make investigative choices to unlock hidden evidence
4. **Interrogate Suspects** - Ask questions; new dialogue unlocks with evidence
5. **Build Your Case** - Review evidence and notes in the Case File
6. **Make Your Accusation** - Identify the culprit and present your evidence

## Cases

### Case 1: The Apartment Murder (Easy)
Sarah Mitchell found dead in her apartment. Locked room. 3 suspects, 6 evidence items, 1 hidden.

### Case 2: The Missing Businessman (Medium)
Robert Thornton vanishes. Ransom note. But nothing is as it seems. 4 suspects, 8 evidence, 2 hidden, plot twist.

### Case 3: The Final Witness (Hard)
The only witness to a decade-old murder is now dead. 5 suspects, 12 evidence, multiple hidden, major twist.
