# Multi-Platform Road Scene Annotation Pipeline (CVAT & Ango Hub)

Computer Vision data annotation and Human-in-the-Loop (HITL) dataset validation project designed for autonomous vehicle perception benchmarking.

## 📌 Features
- Multi-format dataset standardization: **Native CVAT for Images 1.1 XML** and **Ango Hub COCO JSON**.
- Object classes: `Car`, `Pedestrian`, `Bus`, `Motorcycle`, `Traffic Signal`.
- Automated dataset audit script checking bounding-box coordinate integrity and quality scores.

## 📂 Repository Structure
```
├── raw_images/           # Source road scene assets
├── cvat_xml_export/      # Native CVAT 1.1 annotations.xml export
├── ango_coco_json/       # Standard Ango Hub / COCO export format
├── reports/              # QA audit ledger (CSV)
└── validate_cvat_ango.py # Automated validation and integrity audit script
```

## 🚀 Execution
```bash
python validate_cvat_ango.py
```
