# 🏥 Hospital Appointment Booking & Data Analysis

A Python-based Hospital Appointment Booking and Data Analysis project built using Conda, JupyterLab, Pandas, NumPy, Matplotlib, Seaborn, and Pytest.

This project demonstrates appointment booking, patient data validation, data cleaning, exploratory data analysis, visualization, and automated testing using synthetic hospital data.

## 🎯 Project Objectives

- Set up an isolated Python environment using Conda.
- Create and manage a synthetic hospital appointment dataset.
- Build a simple appointment booking system.
- Validate patient and appointment details.
- Perform data cleaning and exploratory data analysis.
- Visualize hospital appointment trends.
- Measure data pipeline execution time.
- Test application functionality using Pytest.

## 🛠️ Technologies Used

- Python 3.11
- Conda
- JupyterLab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Pytest
- JSON
- CSV

## 📂 Project Structure

```text
Day9-Hospital-Appointment/
│
├── config/
│   └── settings.json
│
├── data/
│   ├── appointments.csv
│   ├── cleaned_appointments.csv
│   └── pipeline_output.csv
│
├── notebooks/
│   ├── Hospital_Appointment_Analysis.ipynb
│   └── hospital_appointments_backup.ipynb
│
├── src/
│   └── booking.py
│
├── tests/
│   └── test_booking.py
│
├── create_dataset.py
├── requirements.txt
├── README.md
└── .gitignore
```

## ✨ Key Features

### 1. Appointment Booking System
- Book hospital appointments.
- Validate patient names and ages.
- Validate departments and doctor names.
- Check appointment dates and working hours.
- Prevent duplicate bookings for the same doctor and time.

### 2. Data Analysis
- Department-wise appointment analysis.
- Appointment status distribution.
- Doctor workload analysis.
- Patient age distribution.
- Dataset quality inspection.

### 3. Data Cleaning
- Check missing values.
- Identify duplicate records.
- Remove duplicate records.
- Convert appointment dates into datetime format.
- Export cleaned data into CSV.

### 4. Configuration Management

Hospital settings are maintained separately in `config/settings.json`, including:
- Hospital name.
- Working hours.
- Appointment duration.
- Available departments.
- Patient age limits.

### 5. Automated Testing

The project includes 10 automated tests covering:
- Successful appointment booking.
- Empty patient names.
- Invalid patient ages.
- Past appointment dates.
- Invalid date formats.
- Empty appointment records.
- Duplicate doctor appointments.
- Appointments outside working hours.
- Invalid departments.
- Empty doctor names.

## 📊 Dataset Information

The project uses 10 synthetic hospital appointment records.

Dataset columns:
- patient_name
- age
- department
- doctor
- appointment_date
- appointment_time
- status

**Privacy:** Only fictional demonstration data is used. No real patient information is included.

## ⚡ Performance Measurement

The data pipeline was measured using Python's `time.perf_counter()`.

| Metric | Result |
|---|---:|
| Records processed | 10 |
| Pipeline execution time | 0.044921 seconds |
| Python version | 3.11.18 |

## 🧪 Test Results

All 10 automated tests passed successfully.

| Metric | Result |
|---|---:|
| Total tests | 10 |
| Passed | 10 |
| Failed | 0 |
| Test execution time | 0.74 seconds |
| Testing framework | Pytest |

## 🚀 Installation and Setup

### Step 1: Clone the repository

```bash
git clone https://github.com/charumathicharu333-cpu/Day9-Hospital-Appointment.git
cd Day9-Hospital-Appointment
```

### Step 2: Create a Conda environment

```bash
conda create -n hospital-day9 python=3.11 -y
```

### Step 3: Activate the environment

```bash
conda activate hospital-day9
```

### Step 4: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Create the synthetic dataset

```bash
python create_dataset.py
```

### Step 6: Run automated tests

```bash
python -m pytest tests/test_booking.py -v
```

### Step 7: Launch JupyterLab

```bash
jupyter lab
```

Open `notebooks/Hospital_Appointment_Analysis.ipynb` to explore the analysis.

## 📚 Learning Outcomes

- Practical Conda environment management.
- JupyterLab notebook development.
- Python data analysis and visualization.
- Data cleaning and preprocessing.
- File handling with CSV and JSON.
- Input validation and exception handling.
- Automated testing using Pytest.
- Performance measurement and documentation.
- GitHub project management.

## 👩‍💻 Author

**Charumathi S**

B.E. Computer Science and Engineering

GitHub: https://github.com/charumathicharu333-cpu

LinkedIn: https://www.linkedin.com/in/charumathi-senthilkumar-3a89bb359/

---

⭐ If you find this project useful, feel free to explore the repository!
