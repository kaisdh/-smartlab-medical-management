# Structure du Projet SmartLab
```
smartlab-medical-management/
│
├── smartlab_module/              # Module Odoo principal
│   ├── __init__.py
│   ├── __manifest__.py
│   ├── models/                   # Modèles métier (Patient, Doctor, etc.)
│   │   ├── __init__.py
│   │   ├── medical_patient.py
│   │   ├── medical_doctor.py
│   │   ├── medical_appointment.py
│   │   └── ...
│   ├── views/                    # Interfaces XML
│   │   ├── patient_views.xml
│   │   ├── appointment_views.xml
│   │   └── menu_views.xml
│   ├── wizards/                  # Assistants (Wizards)
│   │   ├── __init__.py
│   │   └── appointment_wizard.py
│   ├── reports/                  # Rapports PDF
│   │   ├── patient_report.xml
│   │   └── prescription_report.xml
│   ├── data/                     # Données initiales
│   │   ├── sequence_data.xml
│   │   └── specialty_data.xml
│   ├── security/                 # Permissions
│   │   ├── ir.model.access.csv
│   │   └── smartlab_security.xml
│   ├── static/                   # Assets frontend
│   │   └── src/
│   │       ├── components/       # Components OWL
│   │       └── scss/             # Styles
│   ├── tests/                    # Tests unitaires
│   │   └── test_patient.py
│   └── requirements.txt
│
├── bi_analytics/                 # Business Intelligence
│   ├── README.md
│   ├── dashboards/
│   └── scripts/
│
├── ai_predictions/               # Intelligence Artificielle
│   ├── README.md
│   ├── models/                   # Modèles ML
│   ├── api.py                    # API Flask
│   ├── train.py                  # Scripts entraînement
│   └── requirements.txt
│
├── docs/                         # Documentation
│   ├── README.md
│   ├── Product_Backlog.md
│   ├── KPI_Dictionary.md
│   ├── AI_Plan.md
│   └── DevOps_Strategy.md
│
├── devops/                       # DevOps
│   ├── docker/
│   │   ├── Dockerfile
│   │   └── docker-compose.yml
│   └── github-actions/
│       └── ci-cd.yml
│
├── .gitignore                    # Fichiers à ignorer
├── README.md                     # Documentation principale
└── STRUCTURE.md                  # Ce fichier
```
