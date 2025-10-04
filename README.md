# Task Tackler - Streamlit Version

A modern, interactive task management and productivity application built with Streamlit, designed to help students and professionals manage their study tasks, track progress, and stay motivated.

## Features

- **Dashboard**: Overview of upcoming deadlines, study history, and weekly study hours
- **AI Smart Calendar**: Interactive calendar with today's schedule
- **Focus Timer**: Pomodoro-style timer for focused work sessions
- **Motivation Zone**: Daily quotes, streak tracking, and achievement statistics

## Installation

1. **Clone or download the project files**
   ```bash
   # If you have git installed
   git clone <repository-url>
   cd task-tackler
   ```

2. **Install Python dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application**
   ```bash
   streamlit run app.py
   ```

4. **Open your browser**
   - The app will automatically open in your default browser
   - If not, navigate to `http://localhost:8501`

## Requirements

- Python 3.7 or higher
- Streamlit 1.28.1
- pandas 2.1.3
- plotly 5.17.0
- streamlit-option-menu 0.3.6

## Usage

### Dashboard
- View upcoming deadlines with priority badges
- Track study history in a clean table format
- Monitor weekly study hours across all days
- Quick access to AI Smart Calendar

### AI Smart Calendar
- Navigate through months using arrow buttons
- View today's schedule in the right panel
- Interactive calendar interface

### Focus Timer
- Start, pause, and reset the 25-minute Pomodoro timer
- Visual timer display with motivational message
- Automatic completion notification

### Motivation Zone
- Daily inspirational quotes
- Current streak tracking
- Achievement statistics (tasks completed, study time, focus rate, goals achieved)

## Customization

The application uses custom CSS styling to match the original HTML design. You can modify:

- Colors and gradients in the CSS section
- Sample data in the Python variables
- Timer duration (currently set to 25 minutes)
- Navigation menu items

## File Structure

```
task-tackler/
├── app.py              # Main Streamlit application
├── requirements.txt    # Python dependencies
├── README.md          # This file
└── jastinemae.html    # Original HTML version (for reference)
```

## Troubleshooting

1. **Port already in use**: If port 8501 is busy, Streamlit will automatically use the next available port
2. **Dependencies issues**: Make sure you're using Python 3.7+ and install all requirements
3. **Timer not working**: The timer uses Streamlit's session state and may need a page refresh if it stops responding

## Development

To modify the application:

1. Edit `app.py` to change functionality
2. Modify the CSS in the `st.markdown()` sections to change styling
3. Update sample data in the Python variables at the top of the file
4. Run `streamlit run app.py` to see changes

## License

This project is for educational purposes. Feel free to modify and use as needed.
