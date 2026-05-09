# 番茄钟 - Pomodoro Timer

## Project Overview
- **Type**: Single-page web application
- **Core functionality**: A Pomodoro timer with work/break intervals, session tracking, and notifications
- **Target users**: Anyone who wants to improve focus using the Pomodoro technique

## Visual & Rendering Specification

### Layout
- Centered card-based UI with a prominent circular timer display
- Dark theme with warm accent colors (tomato red/orange)
- Subtle animations for state transitions

### Color Palette
- Background: Deep navy (#171B26)
- Card background: Dark slate (#1E2433)
- Primary accent: Soft mint green (#D4F6DD)
- Primary dim: Mint with transparency (rgba(212, 246, 221, 0.2))
- Text: Muted blue-gray (#4F5E73)
- Text light: Lighter blue-gray (#62778C)
- Ring background: Charcoal (#2A3241)
- Break mode: Same mint accent

### Typography
- Font: "Outfit" (Google Fonts) - modern, clean geometric sans-serif
- Timer digits: Bold, large size (8rem+)
- Labels: Regular weight, smaller size

### Visual Effects
- Circular progress ring around timer
- Pulse animation when timer completes
- Smooth color transitions between work/break modes
- Subtle hover effects on buttons

## Functional Specification

### Core Features
1. **Timer Display**: MM:SS format, large and centered
2. **Work Session**: 25 minutes default
3. **Short Break**: 5 minutes default
4. **Long Break**: 15 minutes default (after 4 work sessions)
5. **Start/Pause/Reset Controls**: Three buttons
6. **Session Counter**: Shows completed pomodoros (tomatoes)
7. **Auto-transition**: Automatically switch between work and break
8. **Browser Notifications**: Alert when session ends
9. **Audio Alert**: Pleasant chime when timer completes

### User Interactions
- Click "Start" to begin countdown
- Click "Pause" to pause (button changes to "Resume")
- Click "Reset" to reset current session to beginning
- Click "Skip" to skip to next session type

### States
- **Idle**: Timer at starting value, Start button visible
- **Running**: Countdown active, Pause button visible
- **Paused**: Timer frozen, Resume button visible
- **Completed**: Session ended, notification shown, auto-advance prompt

## Audio Specification
- Simple synthesized tone using Web Audio API
- Soft bell/chime sound on completion

## Acceptance Criteria
- Timer counts down accurately
- Work/Break transitions work correctly
- Long break triggers after 4 work sessions
- Notifications appear (with permission)
- Audio plays on completion
- All buttons function correctly
- Responsive design works on mobile