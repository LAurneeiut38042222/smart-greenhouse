# Smart Greenhouse

A Python climate simulator with automatic control, manual overrides and an optional Arduino Uno interface. Run it in JupyterLab with the on-screen keypad or connect a physical keypad, LCD and window servo. The climate readings and pump, fan, light and heater states are simulated.

[Open the notebook and saved results](Proiect_SBC_.ipynb)

## Results

The notebook compares three control strategies across five scenarios over 48 simulated hours each. Automatic control with hysteresis kept conditions within the target range for 91.70% of the time, compared with 14.44% without control. Compared with control without hysteresis, pump switching fell by 74.8% while simulated water use rose by 12.9%.

![Time in the target range and pump switching by scenario](results.png)

## Run without hardware

1. Download [IoT Agriculture 2024](https://www.kaggle.com/datasets/wisam1985/iot-agriculture-2024). Put the extracted file at `archive 1/IoTProcessed_Data.csv` relative to the notebook.
2. Run the following in a Python environment from this directory.

```sh
python -m pip install -r requirements.txt
python -m jupyterlab
```

3. Open `Proiect_SBC_.ipynb` and run the cells in order through section 8. The notebook and interface are in Romanian. GitHub only displays the saved output.
4. Leave Arduino unchecked. Choose a scenario and a duration of 3, 8, 24 or 48 hours. Click **Pornire**. Each step represents five minutes.
5. Press **B**, change a setting, then press **A** to resume automatic control. Wait for the run to finish before running section 9. Inspect the validation table and CSV files in `Rezultate_interfata/`.

## Controls

| Key | Action |
| --- | --- |
| A / B | Automatic / manual mode |
| 1–4 | Set window angle to 0°, 30°, 60° or 90° |
| 5 / 6 | Toggle irrigation / refill pump |
| 7 / 8 / 9 | Toggle light / fan / heater |
| D | Switch simulated devices off |

## Arduino mode

The notebook communicates over USB at 9600 baud. The matching Arduino sketch is not included in this version. With the firmware already loaded, close Serial Monitor, select Arduino, set the correct port and use normal speed for servo movement.

The saved run passed 18 of 18 checks, including Arduino communication and manual commands. The number of checks depends on hardware, scenario and keypad use.

## Data and control logic

The notebook checks timestamps and sensor ranges, splits observations by date and learns fan and pump thresholds with decision trees. The controller applies rules for low water levels, missing readings and conflicting heating and cooling commands.

Laurentiu Alexandru Balaciu · Technical University of Cluj-Napoca
