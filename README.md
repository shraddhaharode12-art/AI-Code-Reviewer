 🤖AI Code Reviewer



An intelligent, automated Python code review assistant powered by Google Gemini and Streamlit. Paste your Python code into the web interface to get instant, educational feedback on syntax, static issues, complexity, and overall code quality.

✨ Key Features

* 🖥️ Interactive Dashboard (app.py): Clean Streamlit UI to submit code and view structured review results.
* 📊 Complexity Analysis (complexity.py): Measures code complexity to help write cleaner, more maintainable functions.
* 🧠 AI Code Review (reviewer.py): Leverages Google's GenAI SDK to detect logic flaws, suggest improvements, and explain best practices.
* 🔍 Static Code Analysis (static_analysis.py): Inspects code structure and potential anti-patterns without executing the code.
* ✅ Syntax Checker (syntax_checker.py): Quickly validates Python syntax before deeper analysis.
* 🛠️ Modular Utilities (utils.py): Reusable helper functions supporting the analysis pipeline.

📂 Project Structure

Show Code

🚀 Quick Start Guide


1. Prerequisites

* Python 3.9+ installed on your system
* A Google Gemini API Key (Get one from Google AI Studio)

2. Clone & Setup Environment

bash
# Clone the repository
git clone https://github.com/shraddhaharode12-art/AI-Code-Reviewer.git
cd AI-Code-Reviewer

# Create and activate virtual environment (Windows PowerShell)
python -m venv venv
.\venv\Scripts\Activate.ps1
Use code with caution.

3. Install Dependencies

bash
pip install streamlit google-genai python-dotenv
Use code with caution.

4. Configure Environment Variables

Create a .env file in the root project folder and add your API key:
env
GEMINI_API_KEY="your_actual_api_key_here"
Use code with caution.

💻 Running the App

Start the Streamlit server from your activated virtual environment:
bash
streamlit run app.py
Use code with caution.
Your browser will automatically open at http://localhost:8501.

🔒 Security Best Practices

* Keep your GEMINI_API_KEY inside the .env file—never hardcode it in .py files.
* Make sure .env and venv/ remain listed in .gitignore.