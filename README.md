# Speech Practice Tool for Language Learning

NOTE: This tool was created for the smarterGerman language learning platform and as such I will not host the entire code base here but only an exapmle lesson. Language learners may use this as a base to adjust to their own language learning. This code is adaptable to all languages. This repo is demonstrated for the German language learning.

![Start Screen](/screenshots/startscreen.png)
![Example Lesson](/screenshots/example.png)
A browser-based speech practice tool designed for language learners, built with vanilla JavaScript, HTML, and CSS using the Web Speech API.  
The application focuses on spoken interaction, pronunciation accuracy, and conversational flow rather than typing.

This project simulates short spoken dialogues where the learner responds verbally to prompts and receives immediate feedback.

---

## Features

- Speech recognition using the Web Speech API
- Voice-based interaction (microphone input)
- Turn-based dialogue practice
- Real-time transcription and validation
- Visual feedback for correct and incorrect spoken responses
- Predefined conversational triggers
- Audio playback for correct model answers
- Keyboard and button controls
- Session completion screen with replay option

---

## Tech Stack

- JavaScript (ES6)
- HTML5
- CSS3
- Web Speech API (SpeechRecognition)
- Audio playback via HTMLAudioElement
- No frameworks or build tools

---

## Project Structure

```text
public/
├── index.html        # Application markup
├── style.css         # Styling and layout
├── script.js         # Core speech recognition and game logic
├── triggers.js       # Dialogue prompts and answer data
└── audio/            # Pre-recorded model answer audio files
```

---

## How the Tool Works

1. The user starts a speaking session.
2. A conversational trigger is displayed (for example, a task or question).
3. The tool may speak first or wait for the learner, depending on turn order.
4. The learner records their spoken response using the microphone.
5. Speech is transcribed and compared to expected answers.
6. Correct responses are highlighted in green.
7. Incorrect responses show the correct model answer.
8. The dialogue progresses through multiple triggers.
9. The session ends with a completion screen.

---

## Interaction Controls

- Click microphone icon to start recording
- CTRL + ENTER to start recording via keyboard
- Right arrow key to advance to the next trigger
- Next button to manually proceed

---

## Language Support

- Designed for German language learning
- Handles special German characters (ä, ö, ü, ß)
- Speech comparison normalizes punctuation and casing
- Model answers are played as audio files for pronunciation reference

---

## Key Concepts Demonstrated

### Speech Recognition

- Continuous speech recognition
- Interim and final result handling
- Language-specific configuration (de-DE)

### Real-Time Feedback

- Live transcription display
- Immediate correctness evaluation
- Visual cues for learner feedback

### Game Logic

- Turn-based dialogue flow
- Trigger progression tracking
- Session completion handling

### DOM Manipulation

- Dynamic rendering of spoken text
- UI state transitions without frameworks
- Keyboard and mouse event handling

---

## Getting Started

### Requirements

- Google Chrome or Chromium-based browser
- Microphone access enabled

### Run Locally

This project does not require any build tools.

```bash
git clone https://github.com/your-username/speech-practice-tool.git
cd speech-practice-tool
open index.html
```

Make sure to allow microphone access when prompted by the browser.

---

## Known Limitations

- Web Speech API support varies by browser
- Accuracy depends on microphone quality and environment
- Speech recognition may behave inconsistently on mobile devices

---

## Possible Improvements

- User-defined vocabulary and dialogues
- Scoring and progress tracking
- Persistent session history
- Multiple language support
- Refactor into modular JavaScript files

---

## What This Project Demonstrates

- Browser-based speech recognition
- Interactive language-learning UX
- Complex state management without frameworks
- Real-time audio and text synchronization
- Event-driven UI design

---

## License

This project is open source and available under the MIT License.
