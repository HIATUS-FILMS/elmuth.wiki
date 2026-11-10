# Installation

## Prerequisites

* [ffplayout](https://github.com/ffplayout/ffplayout) engine up and running. **elmuth** acts as a management interface and scheduler; it communicates with **ffplayout** via its API.
* Python 3.14+. You can check your current version in terminal:
```bash
python3 --version
```

* Git installed on your system to clone the repository.

## Step 1: Clone the Repository

Clone the **elmuth** repo and navigate to the project directory:

```bash
git clone https://github.com/HIATUS-FILMS/elmuth.git
cd elmuth
```

## Step 2: Initialise a Virtual Environment

It is recommended to use a Python virtual environment to keep dependencies isolated:

* Linux : 
```bash
python3 -m venv venv
source venv/bin/activate
```


* Windows : 
```bash
python -m venv venv
.\venv\Scripts\Activate.ps1
```

## Step 3: Install Dependencies

Install all required Python packages via pip:

```bash
pip install -r requirements.txt
```


## Step 4: Launch Elmuth

Run the main application script:

```bash
python3 .\main.py
```

By default, the web interface starts on http://**IP_ADDRESS**:8080

## Step 5: Initial Setup Wizard

On first launch, navigate to the setup page in your web browser:

`http://IP_ADDRESS:8080/setup`