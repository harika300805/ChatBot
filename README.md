# Civic Issue Reporting ChatBot

This project is an intelligent chatbot built with **Python**, **Gradio**, and the **Gemini API**. The chatbot is designed to assist users in reporting and resolving civic issues such as potholes, streetlight problems, garbage collection, and more. The chatbot provides a conversational interface, making it easy for citizens to describe issues and receive guidance or status updates.

## Features

- **Conversational Interface:** Users interact with the chatbot in natural language to report civic problems.
- **Automated Issue Reporting:** The chatbot collects relevant information (location, description, category) and submits reports.
- **Issue Resolution Tracking:** Users can check the status of previously reported issues.
- **Integration with Gemini API:** Leverages AI for understanding user intent and extracting useful information.
- **Web-based UI:** Built with [Gradio](https://gradio.app/) for easy access via a browser.

## Technologies Used

- **Python**: Backend logic and integration.
- **Gradio**: User-friendly web interface for the chatbot.
- **Gemini API**: Natural language processing and AI capabilities.

## How It Works

1. **User Interaction**: The user launches the web interface and starts a conversation with the chatbot.
2. **Issue Reporting**: The chatbot asks relevant questions to gather all necessary details about the civic issue.
3. **Data Processing**: User responses are processed using the Gemini API to extract structured data.
4. **Submission**: The reported issue is logged or forwarded to the appropriate authorities/system.
5. **Follow-up**: Users can inquire about the status of their reports or provide additional details.

## Installation

1. **Clone the Repository**
   ```bash
   git clone https://github.com/harika300805/ChatBot.git
   cd ChatBot
   ```

2. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Set Up Gemini API**
   - Obtain your Gemini API key.
   - Create a `.env` file in the project root and add:
     ```
     GEMINI_API_KEY=your_api_key_here
     ```

4. **Run the Application**
   ```bash
   python app.py
   ```
   The Gradio interface will launch in your browser.

## Usage

- **Report an Issue**: Describe your civic issue (e.g., "There is a pothole on Main Street").
- **Check Status**: Ask about the status of your reported issues (e.g., "What happened to my pothole report?").
- **Get Guidance**: The chatbot will guide you through the process if more details are needed.

## Example Conversation

> **User:** I want to report a broken streetlight near my house.  
> **ChatBot:** Can you share the exact location or landmark?  
> **User:** Near the central park entrance.  
> **ChatBot:** Thank you! Your issue has been reported. We will update you once it is resolved.

## Contributing

Contributions are welcome! Please open an issue or submit a pull request for improvements or bug fixes.

## License

This project is licensed under the [MIT License](LICENSE).

## Acknowledgements

- [Gradio](https://gradio.app/)
- [Gemini API](https://ai.google.dev/)
