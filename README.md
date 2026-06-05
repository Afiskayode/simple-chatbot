# Simple LangChain & OpenAI Chatbot

A simple chatbot built using LangChain and the OpenAI API. It accepts user questions, processes them through a prompt template, and returns answers using GPT-4o-mini.

## Project Structure
```text
├── .env           # Environment variables (API Keys) - Excluded from Git
├── .gitignore     # Git ignore rules
├── main.ipynb     # Jupyter Notebook containing the implementation
└── README.md      # Setup notes and project documentation
```

## Setup Instructions

### 1. Prerequisites
Ensure you have Python installed (version 3.9 or higher recommended) along with `pip`.

### 2. Install Dependencies
Run the following command in your terminal to install the required packages:
```bash
pip install langchain langchain-openai python-dotenv jupyter
```

### 3. Environment Configuration
1. Create a file named `.env` in the root directory of the project.
2. Add your OpenAI API key to the file using the following format:
   ```env
   OPENAI_API_KEY=your_actual_api_key_here
   ```

### 4. Git Security
To ensure your secret API key is never accidentally exposed to public repositories, your `.gitignore` file should contain at least the following lines:
```text
.env
.ipynb_checkpoints/
__pycache__/
```

### 5. Running the Project
1. Launch Jupyter Notebook in your terminal:
   ```bash
   jupyter notebook
   ```
2. Open `main.ipynb`.
3. Run all cells sequentially to initialize the environment, build the LangChain pipeline, and execute the 5 sample test queries.
