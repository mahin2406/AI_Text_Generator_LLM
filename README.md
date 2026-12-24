# AI Text Generator (GPT-2)

An AI-powered mobile application that generates and completes text from a user-provided prompt using OpenAI's GPT-2 language model. The project connects a Python and Flask backend to a mobile interface built with MIT App Inventor, demonstrating how a pretrained large language model (LLM) can be integrated into a real mobile application through a REST API.

## Features

- Generate text from a word, sentence, or short prompt.
- Use a pretrained GPT-2 model through Hugging Face Transformers.
- Connect the mobile application to a Python backend using HTTP requests.
- Display AI-generated text directly within the mobile app.
- Handle empty prompts, API errors, and connection timeouts.
- Access the development backend remotely using ngrok.

## Application Screenshots

<table>
  <tr>
    <th>App Designer View</th>
    <th>AI-Generated Text</th>
  </tr>
  <tr>
    <td align="center"><img src="DesignerView.webp" alt="AI Text Generator mobile interface in the App Inventor designer" width="280"></td>
    <td align="center"><img src="Text_generated.webp" alt="AI Text Generator displaying generated text on a mobile device" width="280"></td>
  </tr>
</table>

### MIT App Inventor Blocks

The blocks below show how the mobile app validates the prompt, sends a JSON request to the Flask API, processes the response, and handles connection errors.

![MIT App Inventor application logic](Backend_APP.webp)

## Technologies Used

| Technology | Purpose |
| --- | --- |
| Python | Backend development and model inference |
| GPT-2 | Pretrained language model for text generation |
| Hugging Face Transformers | Model loading, tokenization, and generation |
| PyTorch | Deep learning framework for running GPT-2 |
| Flask | REST API connecting the model to the mobile app |
| MIT App Inventor | Mobile application interface and event-driven logic |
| ngrok | Exposes the development server to the mobile app over HTTPS |
| Google Colab | Model development and backend experimentation |
| JSON | Data exchange between the mobile app and Flask API |

## How It Works

```mermaid
flowchart TD
    A["User enters a prompt"] --> B["MIT App Inventor mobile app"]
    B -->|HTTP POST /generate| C["ngrok HTTPS tunnel"]
    C --> D["Flask REST API"]
    D --> E["GPT-2 tokenizer and model"]
    E --> F["Generated text"]
    F --> G["JSON response"]
    G --> H["Display generated text in mobile app"]
```

1. The user enters a prompt into the mobile application and presses **Generate Text**.
2. The app checks whether the prompt is empty.
3. If valid, the app sends the prompt as JSON to the Flask API through an ngrok tunnel.
4. The backend tokenizes the prompt and passes it to the pretrained GPT-2 model.
5. GPT-2 generates a continuation by predicting subsequent tokens.
6. The backend decodes the generated tokens into readable text and returns a JSON response.
7. The mobile app extracts the generated text and displays it on the screen.

## API Example

**Endpoint:** `POST /generate`

**Content-Type:** `application/json`

Request:

```json
{
  "prompt": "Once upon a time"
}
```

Example response:

```json
{
  "generated_text": "Once upon a time, there was a small village surrounded by mountains."
}
```

The response above is illustrative. GPT-2 can generate different continuations for the same prompt.

## Project Structure

```text
AI_Text_Generator_LLM/
├── AI_textGenerator_LLM.py    # Python backend and GPT-2 model
├── APP_backend.aia            # MIT App Inventor project
├── DesignerView.webp          # App interface screenshot
├── Text_generated.webp        # Text generation screenshot
├── Backend_APP.webp           # App Inventor blocks screenshot
└── README.md                  # Project documentation
```

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/mahin2406/AI_Text_Generator_LLM.git
cd AI_Text_Generator_LLM
```

### 2. Set Up the Python Backend

Install the required Python libraries in your environment:

```bash
pip install transformers torch flask pyngrok
```

Open `AI_textGenerator_LLM.py` in your Python environment or Google Colab and run the backend setup and server code. The pretrained GPT-2 model will be loaded before requests can be processed.

If the file contains Google Colab-specific commands, run those sections in Colab.

### 3. Configure ngrok

Create an ngrok account and configure your own authentication token using your environment's secret storage. Start an HTTPS tunnel to the Flask server's configured port (5001 in the development setup).

Do not publish authentication tokens or other secrets in your repository.

### 4. Set Up the Mobile Application

1. Open [MIT App Inventor](https://ai2.appinventor.mit.edu/).
2. Select **Projects → Import project (.aia) from my computer**.
3. Import `APP_backend.aia`.
4. Open the Blocks editor.
5. Update the `Web1.Url` block with your active ngrok URL followed by `/generate`.

```text
https://YOUR-NGROK-DOMAIN/generate
```

6. Connect a mobile device using the MIT AI2 Companion and test the application.

### 5. Generate Text

Enter a prompt, press **Generate Text**, and wait for the model's response.

> **Note:** The Flask server and ngrok tunnel must remain active while using the app. If the backend session stops or the tunnel URL changes, the application may need to be reconnected.

## What I Learned

Through this project, I gained hands-on experience with:

- Natural language processing (NLP) and pretrained language models.
- Tokenization and autoregressive text generation.
- Building REST APIs using Flask.
- Integrating an AI model with a mobile application.
- Sending and receiving JSON data through HTTP requests.
- Testing and debugging communication between frontend and backend systems.

## Future Improvements

- Add adjustable text generation settings, such as temperature and output length.
- Add support for newer open-source language models.
- Allow users to save and share generated text.
- Deploy the backend on a persistent cloud service.
- Improve the mobile interface and add more robust response validation.

## Limitations

GPT-2 generates text based on learned language patterns. Its responses may contain inaccurate, incomplete, or inappropriate information and should not be treated as verified facts.

## Author

**Mahin Patel**

- GitHub: [@mahin2406](https://github.com/mahin2406)
- LinkedIn: [Mahin Patel](https://www.linkedin.com/in/mahinpatel2406/)
- Portfolio: [mahinpatel.com](https://mahinpatel.com)
