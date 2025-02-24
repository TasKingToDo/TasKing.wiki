Below is the code that is used to prompt the Gemini AI from command line and return the user's prompt and the ai response to the database. in order for this script to work you will need: 
1. an Admin Key to a firebase database (which can be found in Project Overview -> Settings -> Service accounts -> Firebase Admin SDK).
2. a Google AI API key. (which can be found [here](https://aistudio.google.com/apikey)).
3. the required Python libraries 'firebase-admin' and 'google-generativeai' \
(can be installed using `pip install firebase-admin google-generativeai`)

### Import statments and debug value:
```python
import google.generativeai as genai
import firebase_admin
from firebase_admin import credentials
from firebase_admin import firestore

DEBUG = False
```
### Set up the firebase for the code, and Gemini AI:
```python
# Firebase setup (Firestore)
cred = credentials.Certificate("PATH TO CREDENTIAL JSON")
firebase_admin.initialize_app(cred) #No database url needed for firestore.
db = firestore.client()

# Gemini setup
# transport rest to get rid of big scary error
genai.configure(api_key="API_KEY_HERE", transport='rest') 
model = genai.GenerativeModel('gemini-pro')
```
### Function to prompt gemini for a response.
```python
def get_gemini_response(prompt):
    """Sends a prompt to Gemini and returns the response."""
    try:
        response = model.generate_content(prompt)
        return response.text
    except Exception as e:
        return f"An error occurred: {e}"
```
### Function used to push the AI response to the firestore database. 
Send to the database under the collection named 'chat_logs' and a random document id, with the fields ai_response and user_input. Contains a debug statement for printing the document's ID.
```python
def push_to_firestore(user_input, ai_response):
    """Pushes user input and AI response to Firestore."""
    doc_ref = db.collection('chat_logs').document() # creates doc with random ID 
    doc_ref.set({
        'user_input': user_input,
        'ai_response': ai_response
    })
    if DEBUG:
        print(f"Data pushed to Firestore: {doc_ref.id}")
```
### Main function (and cmdline prompt). 
Calls the previous functions to prompts the user to give the AI a question/prompt, and send that prompt to the database.
```python
def main():
    """Gets user input, sends it to Gemini, and pushes to Firestore."""
    while True:
        user_input = input("Ask a question (or type 'exit'): ")
        if user_input.lower() == "exit":
            break
        if not user_input:
            continue

        ai_response = get_gemini_response(user_input)
        print(ai_response)
        push_to_firestore(user_input, ai_response)

if __name__ == "__main__":
    main()
```