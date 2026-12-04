# Engineering-temp-classifier

A simple machine learning diagnostic app that classifies individual temperature readings from industrial motor sensors—**Ambient Air**, **Stator Winding**, and **Coolant**—separately as **Optimal**, **Check**, or **Critical**.

Built using raw sensor data from an engineering firm, this project can serve as a starting point for industrial alarm systems and diagnostic monitoring tools.

![Motor Temperature Diagnostics App](Screenshot%202026-12-04%20084525.png)

## How It Works

1. Loads raw sensor readings (`ambient`, `stator_winding`, and `coolant`) from `./input/measures.csv`.
2. Draws a 20-point representative sample across each sensor's range using quantile binning.
3. Trains three separate **Logistic Regression** models (`scikit-learn`)—one for each component—so every temperature is diagnosed independently rather than as a single combined score.
4. Takes temperature inputs (°C) through a **Streamlit** web interface (`app.py`) and flags each component as:
   - **Optimal** 🟢
   - **Check** (needs attention) 🟡
   - **Critical** 🔴
   h

## How to Run

1. **Install dependencies:**
   ```bash
   pip install streamlit numpy pandas scikit-learn