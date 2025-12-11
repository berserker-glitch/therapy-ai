# AI Chat with Mental Health Support

A Next.js application featuring an AI chat interface with mental health support, powered by Google Gemini and Hugging Face sentiment analysis.

## Features

- 🤖 **AI Mental Health Companion**: Empathetic responses using Gemini AI with psychiatric persona
- 🧠 **Sentiment Analysis**: Real-time sentiment detection using Hugging Face transformers
- 🚨 **Crisis Detection**: Automatic detection of crisis keywords with safety responses
- 💬 **Beautiful Chat Interface**: Animated, responsive chat UI with dark mode
- 🎙️ **Real-time Speech-to-Text**: Live transcription using Hugging Face Whisper API with 2-second chunks
- 🛡️ **Safety First**: Built-in safeguards for mental health conversations
- 🗣️ **Voice Input**: Click microphone to speak, see text appear in real-time as you talk

## Tech Stack

- **Frontend**: Next.js 14, TypeScript, Tailwind CSS, Framer Motion
- **AI**: Google Gemini API for conversations
- **Sentiment**: Hugging Face Transformers API
- **Speech-to-Text**: Hugging Face Whisper API (openai/whisper-tiny.en)
- **Testing**: Jest with mocked API responses

## Setup Instructions

### 1. Clone and Install

```bash
git clone <your-repo>
cd ai-chat
npm install
```

### 2. Get API Keys

#### Hugging Face API Key (Free Tier)
1. Go to [Hugging Face](https://huggingface.co/join)
2. Create a free account
3. Navigate to [Settings > Access Tokens](https://huggingface.co/settings/tokens)
4. Click "New token"
5. Name it (e.g., "ai-chat-sentiment")
6. Select "Read" permissions
7. Copy the generated token

#### Google Gemini API Key (Free Tier)
1. Go to [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Sign in with your Google account
3. Click "Create API Key"
4. Copy the generated key

### 3. Environment Setup

Copy the environment file and add your API keys:

```bash
cp .env.example .env.local
```

Edit `.env.local`:

```env
# Add your Gemini API key here
GEMINI_API_KEY=your_actual_gemini_api_key_here

# Add your Hugging Face API key here
HF_API_KEY=your_actual_huggingface_api_key_here

# Client-side Hugging Face API key for speech-to-text (same key as above)
NEXT_PUBLIC_HF_API_KEY=your_actual_huggingface_api_key_here

NODE_ENV=development
```

### 4. Run the Application

```bash
npm run dev
```

Visit [http://localhost:3000](http://localhost:3000)

## Using Speech-to-Text

1. **Click the microphone button** in the chat input area
2. **Allow microphone access** when prompted by your browser
3. **Start speaking** - you'll see transcribed text appear in real-time
4. **Visual indicators**:
   - 🔴 Red dot: Recording active
   - 🔵 Blue dot: Transcribing audio chunk
   - ⏱️ Timer: Shows recording duration
5. **Click the stop button** (square icon) to finish recording
6. **Send your message** as normal or continue typing

### Speech-to-Text Features

- **Real-time transcription**: Text appears as you speak
- **2-second audio chunks**: Processed for optimal speed/accuracy balance
- **Automatic silence detection**: Skips empty audio chunks
- **Retry logic**: Handles API rate limits and model loading
- **Error handling**: Graceful fallback when transcription fails
- **Privacy-focused**: Audio is only sent to Hugging Face for transcription

## Testing the Integration

In development mode, you'll see a "Sentiment Testing" panel in the bottom-right corner:

1. **Test HF Connection**: Click to verify your Hugging Face API key works
2. **Analyze Sentiment**: Enter text to test sentiment analysis

### Test Examples

Try these messages to test different features:

- **Positive**: "I'm feeling great today and excited about life!"
- **Negative**: "I'm feeling really sad and overwhelmed lately"
- **Crisis** (⚠️ Be careful): "I feel hopeless" (triggers safety response)
- **Neutral**: "What's the weather like?"

## How It Works

### 1. Safety Pipeline

```
User Message → Crisis Detection → Sentiment Analysis → AI Response
     ↓              ↓                    ↓              ↓
Text Input → Check Keywords → HF Analysis → Gemini AI
     ↓              ↓                    ↓              ↓
"I'm sad" → No Crisis → NEG Sentiment → Calming Response
```

### 2. Crisis Detection

The system scans for keywords like:
- `suicide`, `kill myself`, `hopeless`
- `worthless`, `can't go on`, `end it`
- And 15+ other crisis indicators

When detected, it bypasses AI and returns:
> "It sounds like you're going through a very painful time. You matter and you're not alone. If you feel you might harm yourself, please reach out right now: in the US dial 988, in the UK & Ireland call Samaritans at 116 123..."

### 3. Sentiment-Aware Responses

The AI adapts its tone based on sentiment:
- **Negative**: Calming, reassuring tone
- **Neutral**: Supportive, helpful tone  
- **Positive**: Uplifting, encouraging tone

## API Endpoints

- `POST /api/chat` - Main chat endpoint
- `GET /api/test-hf` - Test Hugging Face connection
- `POST /api/test-hf` - Test sentiment analysis

## Development

### Running Tests

```bash
npm test
```

Tests cover:
- Crisis keyword detection
- Sentiment analysis with mocked HF API
- Fallback behavior when APIs fail
- Rate limiting handling

### Project Structure

```
src/
├── app/
│   ├── api/chat/          # Main chat API
│   ├── api/test-hf/       # HF testing API
│   └── page.tsx           # Main page
├── components/ui/
│   ├── animated-ai-chat.tsx    # Main chat interface
│   └── sentiment-tester.tsx    # Dev testing panel
├── contexts/
│   └── ChatContext.tsx         # Chat state management
├── services/
│   ├── aiResponder.ts          # Main AI pipeline
│   ├── gemini.ts              # Gemini API integration
│   ├── sentiment.ts           # HF sentiment analysis
│   ├── safetyKeywords.ts      # Crisis detection
│   └── systemPrompt.ts        # AI persona prompts
└── types/
    └── shared.ts              # TypeScript interfaces
```

## Deployment

1. Add environment variables to your deployment platform
2. Ensure both API keys are set
3. Deploy as a standard Next.js application

## Rate Limits & Costs

### Hugging Face (Free Tier)
- 1,000 requests/month
- Rate limited, but falls back to keyword-based sentiment
- Models may take 10-20 seconds to "warm up" on first use

### Google Gemini (Free Tier)
- 15 requests/minute
- 1,500 requests/day
- 1 million tokens/month

## Troubleshooting

### Common Issues

1. **"HF connection failed"**
   - Check your `HF_API_KEY` in `.env.local`
   - Try the connection test in the dev panel

2. **"Model loading" errors**
   - HF models need to "warm up" - wait 20 seconds and retry
   - The system will fallback to keyword-based sentiment

3. **Gemini API errors**
   - Verify `GEMINI_API_KEY` is correct
   - Check rate limits (15/minute, 1500/day)

4. **Chat not responding**
   - Check browser console for errors
   - Verify both API keys are set

### Debug Mode

In development, check the browser console and terminal logs for detailed information about:
- API calls and responses
- Sentiment analysis results
- Crisis detection triggers
- Fallback behavior

## Contributing

1. Fork the repository
2. Create a feature branch
3. Add tests for new features
4. Ensure all tests pass
5. Submit a pull request

## License

MIT License - see LICENSE file for details 