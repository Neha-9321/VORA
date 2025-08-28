# VORA - Voice-Operated Responsive Assistant

VORA is an intelligent chat assistant with voice recognition capabilities, built with Python and Tkinter. It provides a modern, user-friendly interface for interacting with an AI assistant using both text and voice commands.

## Features

- 🎙️ **Voice Input**: Speak your queries using your microphone
- ✍️ **Text Input**: Type your questions directly in the chat interface
- 🎨 **Modern UI**: Clean, responsive design with a purple-themed interface
- 🔄 **Interactive Chat**: Real-time conversation with the AI assistant
- 🎯 **Quick Actions**: Easy-to-use buttons for common operations
- 📱 **Responsive Design**: Adapts to different window sizes

## Requirements

- Python 3.7+
- Tkinter (usually comes with Python)
- SpeechRecognition
- PyAudio (for microphone access)

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/VORA.git
   cd VORA
   ```

2. Install the required packages:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

1. Run the application:
   ```bash
   python vir/GUI.py
   ```

2. Interact with VORA:
   - Click the "Ask" button and speak to use voice input
   - Type your message and click "Send" for text input
   - Use the "Delete" button to clear the input field

## Project Structure

- `vir/GUI.py` - Main application window and interface
- `vir/speech_to_text.py` - Handles voice recognition
- `vir/action.py` - Processes user input and generates responses
- `vir/weather.py` - Weather-related functionality (if implemented)

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Screenshot

![VORA Chat Assistant](screenshot.png)

## Future Enhancements

- Add more voice commands and responses
- Implement natural language processing for better understanding
- Add support for multiple languages
- Include more interactive features and integrations
