# Twin-FM · Snowdon Towers digital twin (DIG521 Week 02)

## Why this project
Buildings are measured more than ever, but the numbers rarely tell us what occupants actually experience.
Twin-FM is a small, architect-built test of that gap: it follows one building from the design model
to comfort simulation, sensor placement and a live dashboard, and asks where the data stays true
to the building, and where it starts to give confident but wrong answers.

## Pipeline
1. **Model:** Revit 2027 sample building (Snowdon Towers)
2. **Comfort:** EnergyPlus / OpenStudio free-running summer run, Madrid climate (TMYx 2009-2023)
3. **Sensors:** 109 virtual sensors placed by Dynamo from the building geometry (front = hottest façade, back = deep in the room, interior)
4. **Brain:** a machine-learning model that detects a stuck cooling-coil valve (recall 0.995, simulated data)
5. **Screen:** this Streamlit dashboard, with live Madrid weather from Open-Meteo

## Limits (honest)
Prototype on simulated data. No real occupants yet; the next step is a real building and the people who use it.

## Author
Ali Nasser, architect & computational designer, MSc Data Science (Schiller International University, Madrid)
[LinkedIn](https://www.linkedin.com/in/alinassers/) · [Portfolio](https://alinasser-architect.netlify.app) · [Live dashboard](https://twinfm-snowdon.streamlit.app)

---

Live dashboard of a small building digital twin built by an architect:
Revit model → EnergyPlus comfort analysis → Dynamo sensor placement → IoT mesh → this page.

- **Live:** Madrid weather from the Open-Meteo API.
- **Simulated:** 109 virtual sensors (FRONT near the hottest facade, BACK deep in the room, INTERIOR),
  values from an EnergyPlus free-running summer run of the Revit model.
- **No tracking cookies, no personal data.**

Run locally: `pip install -r requirements.txt` then `streamlit run app.py`.

Sources: Snowdon Towers (Autodesk Revit 2027 sample), EnergyPlus 24.1 / OpenStudio 3.8,
Madrid TMYx 2009-2023 (climate.onebuilding.org), Open-Meteo (CC BY 4.0).
