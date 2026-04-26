# AI-Powered Call Routing IVR System

An intelligent voice-based call routing system built with **FreePBX**, **Asterisk**, **Python AGI**, **Speech-to-Text**, and **FastText NLP**.

This project analyzes caller speech, detects the caller's intent, and automatically routes the call to the correct department or extension.

> This repository is a sanitized public version of the project structure. Real API keys, internal phone numbers, production IP addresses, and institution-specific private data must not be committed.

---

## Overview

Traditional IVR systems usually require callers to press menu numbers. This project improves that flow by allowing callers to explain their request naturally. The system transcribes the caller's speech, classifies the request, and routes the call automatically.

Example caller requests:

- "I want to report a water outage."
- "I need information about property tax."
- "I want to reach the cleaning department."
- "There is an injured animal on the street."

The system combines machine learning classification with rule-based safety checks to improve routing accuracy in real-world telephone audio conditions.

---

## Key Features

- Voice-based call routing
- Speech-to-Text integration
- FastText-based intent classification
- Rule-based fallback and hard override logic
- Business-hours and after-hours call routing
- Department-specific routing scopes
- Asterisk AGI integration
- Logging and trace monitoring
- Dataset preparation and model testing workflow
- Public-safe example configuration files

---

## Tech Stack

| Area | Technologies |
|---|---|
| Telephony | Asterisk, FreePBX, IVR, AGI |
| Backend | Python, Bash |
| AI / NLP | FastText, Speech-to-Text, intent classification |
| System | Linux, systemd, cron |
| Monitoring | JSONL trace logs, dashboard concept |
| Testing | CLI dry-run tests, call-flow logs |

---

## System Architecture

```text
Caller
  │
  ▼
FreePBX / Asterisk IVR
  │
  ▼
Audio Recording
  │
  ▼
Speech-to-Text
  │
  ▼
Text Normalization
  │
  ▼
Rule-Based Checks + FastText Classification
  │
  ▼
Intent → Extension Mapping
  │
  ▼
Asterisk Dialplan Transfer
```

Detailed architecture notes are available in [`docs/architecture.md`](docs/architecture.md).

---

## Repository Structure

```text
ai-call-routing-ivr/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── docs/
│   ├── architecture.md
│   ├── call-flow.md
│   ├── model-training.md
│   └── security.md
│
├── src/
│   ├── agi/
│   │   └── fasttext_yonlendir_example.py
│   ├── dashboard/
│   │   └── README.md
│   └── utils/
│
├── configs/
│   ├── environment_example.env
│   └── extensions_custom_example.conf
│
├── dataset/
│   ├── sample_dataset.txt
│   └── label_mapping_example.json
│
├── models/
│   └── README.md
│
└── screenshots/
    └── .gitkeep
```

---

## Call Flow

1. The caller reaches the main IVR.
2. Asterisk records the caller's voice input.
3. The audio is converted to a Speech-to-Text compatible format.
4. The transcribed text is normalized.
5. The system first checks high-priority rule-based patterns.
6. If no direct rule matches, the FastText model predicts the most likely intent.
7. If the confidence score is high enough, the call is routed to the mapped extension.
8. If the score is low, the system can ask the caller to repeat or transfer to a fallback call center/operator.

More details: [`docs/call-flow.md`](docs/call-flow.md)

---

## Model Training

The routing model is trained with labeled Turkish caller request examples.

Example dataset format:

```text
__label__WATER_OUTAGE suyum kesildi
__label__PROPERTY_TAX emlak vergisi hakkında bilgi almak istiyorum
__label__CLEANING_DEPARTMENT çöp konteyneri doldu
```

Example FastText training command:

```bash
./fasttext supervised \
  -input dataset_train.txt \
  -output call_routing_model \
  -epoch 80 \
  -lr 0.25 \
  -wordNgrams 3 \
  -dim 120 \
  -minCount 1 \
  -loss softmax
```

More details: [`docs/model-training.md`](docs/model-training.md)

---

## Example Environment Variables

Create a local `.env` file based on [`configs/environment_example.env`](configs/environment_example.env).

```env
STT_PROVIDER=openai_or_azure
OPENAI_API_KEY=your_api_key_here
AZURE_SPEECH_KEY=your_azure_speech_key_here
AZURE_REGION=westeurope
FASTTEXT_MODEL_PATH=/path/to/model.bin
ROUTE_TRACE_PATH=/var/log/asterisk/ai_route_trace.jsonl
```

Never commit real secrets.

---

## Example Dry Run

The AGI script can be tested with text input before connecting it to live calls:

```bash
python3 src/agi/fasttext_yonlendir_example.py --dry --text "su sayacım arızalı" --scope ALL
```

Expected example output:

```text
AI_STT="su sayacım arızalı"
YONLENDIR_DAHILI="XXXX"
AI_CONFIDENCE="0.87"
AI_REASON="rule_or_model_prediction"
```

---

## Screenshots

Recommended screenshots for the repository:

- FreePBX IVR flow
- Asterisk CLI test output
- AI routing dashboard
- Model training / test metrics
- Sanitized call trace log example

Put images inside the `screenshots/` folder and reference them like this:

```md
![Dashboard](screenshots/dashboard.png)
```

---

## Security Notes

Do not commit:

- API keys
- Real phone numbers
- Internal extension lists
- Production IP addresses
- Customer or citizen data
- Raw call recordings
- Private institution documents

See [`docs/security.md`](docs/security.md).

---

## Roadmap

- [ ] Add repeat prompt for low-confidence predictions
- [ ] Add confidence-based fallback routing
- [ ] Improve dataset quality with real anonymized examples
- [ ] Add dashboard screenshots
- [ ] Add installation guide
- [ ] Add Docker-based local testing environment
- [ ] Add unit tests for text normalization and rule matching

---

## Author

**Ensar Çiçek**

- LinkedIn: [linkedin.com/in/ensarcicekkk](https://linkedin.com/in/ensarcicekkk)
- Email: ensarcckk@gmail.com

---

## License

This project is licensed under the MIT License.
