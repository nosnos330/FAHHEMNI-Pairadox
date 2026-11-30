
# FAHHEMNI (فهّمني)
**Two minds. One paradox. AI that teaches, not tells.**

FAHHEMNI is an AI math tutor for learners aged 9 to 15. It never gives the
final answer. It finds the mistake, builds a bridge from something the
learner already knows, and explains in Tunisian Derja.

Built at the Teach2Reach hackathon by team Pairadox.

## How it works
1. Mistake Detective: finds the exact mistake and names the concept
2. Bridge: connects it to an everyday picture
3. Derja to Discovery: explains in Derja, then asks one small question

## Run it
1. Install Python 3.12 or newer
2. pip install -r requirements.txt
3. Create a .env file with: GEMINI_API_KEY=your_key
4. python app.py
5. Open http://127.0.0.1:5000

## AI modes
- Private mode: install Ollama (ollama.com), run `ollama pull qwen3:1.7b`
  and keep Ollama running. No internet needed.
- Online mode: put GEMINI_API_KEY=your_key in a .env file.
  Needs internet.

## Team
Pairadox: [nourcenne] and [noor il islem]
