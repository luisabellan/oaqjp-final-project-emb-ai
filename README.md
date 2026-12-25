# Final project

A Flask web application that detects anger, disgust, fear, joy and sadness in a
text with the Watson NLP library.

- `EmotionDetection/` - the package that calls Watson NLP
- `server.py` - the Flask application
- `test_emotion_detection.py` - the unit tests

Repository: https://github.com/luisabellan/oaqjp-final-project-emb-ai

## Installation

Requires Python 3.

```bash
git clone https://github.com/luisabellan/oaqjp-final-project-emb-ai final_project
cd final_project
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install flask requests pylint
```

## Run

```bash
python3 server.py
```

Then open http://localhost:5000.

The Watson NLP service is only reachable from the course lab environment, so
analysing a text fails elsewhere. In the lab, open the application through
"Launch Application" on port 5000.

## Tests and static analysis

```bash
python3 test_emotion_detection.py
python3 -m pylint server.py
```

## Screenshots

A statement being analysed:

![Result for "I think I am having fun"](answers/6b_deployment_test.png)

A blank entry:

![Error message for a blank entry](answers/7c_error_handling_interface.png)
