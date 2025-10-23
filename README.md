#  A modern data engineering project run by Airflow with Snowflake for storing data and dbt for transformations and tests

##  About the Project  
This project was carried out as part of the **Big Data and Applications** course.  
It represents a **complete end-to-end data engineering pipeline**, integrating three essential technologies in modern data ecosystems:  

- **dbt (Data Build Tool)** for data transformation and modeling  
- **Snowflake** as a cloud-based data warehouse  
- **Apache Airflow** for scheduling, automation, and workflow orchestration  

The goal is to demonstrate how raw data can be **ingested, transformed, and made available for analytics** through a professional-grade, automated workflow.  

---

## 🧩 What is dbt?  
**dbt (Data Build Tool)** is a powerful open-source framework that enables data teams to **transform data directly in the warehouse** using SQL and software engineering best practices such as:  

- Version control with Git  
- Modular and reusable SQL models  
- Automated testing and documentation  
- Continuous Integration / Continuous Deployment (CI/CD)  

In simple terms, **dbt helps data engineers focus on modeling and quality**, while the tool takes care of building, testing, and maintaining transformations efficiently.  

---

##  Tech Stack  
- **dbt Core** → Data transformation and modeling  
- **Snowflake** → Cloud data warehouse for storage and computation  
- **Apache Airflow** → Workflow orchestration and task scheduling  
- **Python** → Automation and scripting  
- **Git** → Version control and collaboration  

---

## 🗂️ Project Structure  
```bash
snowflake_data_project/
│── models/                 # dbt models (staging, marts, transformations)
│── dags/                   # Airflow DAGs for scheduling data pipelines
│── logs/                   # Airflow logs and execution tracking
│── seeds/                  # Sample data used for testing dbt models
│── macros/                 # Reusable dbt macros and SQL snippets
│── dbt_project.yml         # dbt project configuration
│── README.md               # Project documentation
```

---

## Setup & Installation  

### 1️. Clone the Repository  
```bash
git clone https://github.com/haf0g/dbt_snowflake_project.git
cd dbt_snowflake_project
```

### 2️. Create and Activate a Virtual Environment  
```bash
python -m venv venv
# Activate it:
source venv/bin/activate  # macOS/Linux
venv\Scripts\activate     # Windows
```

### 3️.  Configure dbt Connection to Snowflake  
Edit the `profiles.yml` file located in `~/.dbt/` to include your Snowflake credentials:  
```yaml
snowflake_project:
  outputs:
    dev:
      account: your_snowflake_account
      database: finance_db
      user: dbt_user
      password: your_password
      warehouse: finance_wh
      role: ACCOUNTADMIN
      schema: raw
      type: snowflake
  target: dev
```

### 4️. Run dbt Models  
```bash
dbt run          # Executes data transformations
dbt test         # Validates data quality and integrity
```

### 5️. Launch Apache Airflow  
```bash
airflow standalone
```
Then open your browser at `http://localhost:8080` to access the Airflow UI.  

---

## Learning Outcomes  
Through this project, we learned how to:  
- Build a modular and maintainable **data transformation workflow** using dbt  
- Connect and manage data in **Snowflake**  
- Automate and monitor workflows with **Apache Airflow**  
- Apply real-world **Big Data engineering practices** from end to end  
