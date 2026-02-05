# Chinese Job Recruitment Dataset ETL Pipeline

A comprehensive ETL (Extract, Transform, Load) pipeline for cleaning, validating, and analyzing a large-scale Chinese job recruitment dataset (Zhaopin 2019). This project implements data quality checks, field-level cleaning, row-level validation, and duplicate detection with detailed analysis and visualization.

## 📊 Dataset Overview

- **Source**: Zhaopin Job Database (2019)
- **Records**: 1,606,289 initial rows
- **Valid Records**: 623,522 rows (38.8% after full validation)
- **Key Fields**: Name, Email, Phone, Birthday, ID Card, Position, Salary, etc.

## 🎯 Project Features

### Data Cleaning
- **Email Column**: RFC 5321 validation with placeholder detection
- **Name Column**: Chinese naming conventions (minimum 2 characters), placeholder removal
- **Birthday Column**: Multi-format date parsing (5 formats) → standardized YYYY-MM-DD
- **ID Card Column**: 18-digit Chinese ID validation with checksum verification
- **Phone Column**: 7-15 digit validation, full-width numeral conversion, leading zero checks

### Data Validation
- **Column-Level Validation**: Separate valid/invalid entries into distinct files
- **Row-Level Validation**: 7 business logic rules including:
  - Contact method presence (email or phone)
  - Personal identifier verification (ID card or name+birthday)
  - Name length requirements (≥2 characters)
  - Age validation (≥16 years old)
  - Age consistency checks (ID card vs birthday)
  - Data completeness (≥3 non-empty fields)
  - Quality checks (suspicious patterns in phone)

### Duplicate Detection
- **Combination 1**: `id_card + phone + email` (strict identifier-based)
- **Combination 2**: `name + birthday + email` (personal information-based)
- Identifies 38.65-38.68% duplicate records
- Produces separate files for duplicates and unique records

### Post-Analysis Visualization
4 comprehensive charts comparing preprocessed vs cleaned data:
1. **Data Loss Funnel** - Rows retained at each pipeline stage
2. **Field-by-Field Completeness** - Data quality by column
3. **Quality Score Progression** - Overall quality improvement
4. **Processing Summary Dashboard** - Comprehensive metrics

## 📁 Project Structure

```
Chinese_dataset/
├── zhaopin_data.ipynb              # Main ETL pipeline notebook
├── datasets/
│   ├── raw/                        # Original data
│   │   └── zhaopinDB-2019.csv
│   ├── processed/                  # Cleaned & validated data
│   │   ├── zhaopin_data_*_cleaned.csv
│   │   ├── zhaopin_data_*_validated.csv
│   │   ├── zhaopin_data_row_validated.csv
│   │   ├── unique_*.csv
│   │   ├── duplicates_*.csv
│   │   └── *_visualization.png
│   ├── garbage/                    # Invalid records for review
│   │   └── zhaopin_data_*_invalid_garbage.csv
│   ├── logs/                       # Processing logs
│   └── to_be_ingested/            # Final datasets ready for use
├── .gitignore                      # Git ignore rules
├── README.md                       # This file
├── requirements.txt                # Python dependencies
└── PIPELINE.md                     # Detailed pipeline documentation
```

## 🚀 Quick Start

### Prerequisites
- Python 3.7+
- Jupyter Notebook
- pandas, numpy, matplotlib, seaborn

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd Chinese_dataset

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Running the Pipeline

```bash
# Open Jupyter Notebook
jupyter notebook

# Run zhaopin_data.ipynb
# The notebook contains all pipeline steps with example usage cells
```

## 📊 Pipeline Stages

### Stage 1: Data Loading & Initial Exploration
- Load raw dataset
- Analyze column distributions
- Identify missing values and data types
- Generate initial data quality metrics

### Stage 2: Column-Level Cleaning
- `clean_email_column()` - Email validation and standardization
- `clean_name_column()` - Name cleaning with min_length=2
- `clean_birthday_column()` - Multi-format date parsing
- `clean_id_card_column()` - Chinese ID validation with checksum
- `clean_phone_column()` - Phone number validation & full-width conversion

**Result**: 1,606,289 rows with standardized data

### Stage 3: Column-Level Validation
- `validate_email_column()` - Separate valid/invalid emails
- `validate_name_column()` - Validate name requirements
- `validate_birthday_column()` - Validate date format and ranges
- `validate_id_card_column()` - Validate ID structure and checksum
- `validate_phone_column()` - Validate phone format and patterns

**Result**: 624,608 valid rows (38.9% of original)

### Stage 4: Duplicate Detection
- Check for duplicates using two combinations:
  1. `id_card + phone + email` → 383,005 unique (61.32%)
  2. `name + birthday + email` → 383,201 unique (61.35%)
- Generate separate files for duplicates and unique records

### Stage 5: Row-Level Validation
- Apply business logic rules to each row
- Identify rows with data quality issues
- Generate error reports with categorized issues

**Result**: 623,522 rows pass all validation rules (38.8%)

### Stage 6: Post-Analysis & Visualization
- Compare raw vs cleaned vs validated datasets
- Generate 4 visualization charts
- Calculate quality metrics at each stage

## 📈 Key Metrics

| Metric | Raw | Cleaned | Validated | Row-Checked |
|--------|-----|---------|-----------|------------|
| Total Rows | 1,606,289 | 1,606,289 | 624,608 | 623,522 |
| Retention | 100% | 100% | 38.9% | 38.8% |
| Quality Score | 0% | 100% | 100% | 100% |

## 🔍 Validation Rules

### Email Validation
- RFC 5321 format compliance
- Placeholder pattern removal
- Domain validation

### Name Validation
- Minimum 2 characters (Chinese standard)
- Placeholder detection (10+ common patterns)
- Character set validation (Latin + CJK)

### Birthday Validation
- Format: YYYY-MM-DD (standardized)
- Year range: 1920-2010 (allowing 16-106 year age range)
- No future dates
- Valid calendar dates

### ID Card Validation
- Format: 18 digits (RRRRRRYYYYMMDDXXXC)
- Birth date validation
- Checksum verification (official algorithm)

### Phone Validation
- Length: 7-15 digits
- 7-digit: must start with 1-9 (not 0)
- 8-15 digit: all accepted
- Full-width numeral conversion (０-９ → 0-9)

### Row-Level Validation
1. **Contact Method**: email OR phone required
2. **Identifier**: id_card OR (name + birthday)
3. **Name**: minimum 2 characters
4. **Age**: minimum 16 years old
5. **Consistency**: age from ID card matches birthday (±1 year)
6. **Completeness**: at least 3 non-empty fields
7. **Quality**: no suspicious phone patterns

## 📝 Function Reference

All functions are documented in the Jupyter notebook with docstrings. Key functions:

```python
# Cleaning functions
clean_email_column(input_file, output_file)
clean_name_column(input_file, output_file, min_length=2)
clean_birthday_column(input_file, output_file)
clean_id_card_column(input_file, output_file)
clean_phone_column(input_file, output_file)

# Validation functions
validate_email_column(input_file, output_file, garbage_file)
validate_name_column(input_file, output_file, garbage_file, min_length=2)
validate_birthday_column(input_file, output_file, garbage_file)
validate_id_card_column(input_file, output_file, garbage_file)
validate_phone_column(input_file, output_file, garbage_file)

# Duplicate detection
check_duplicates(input_file, output_dir)

# Row-level validation
validate_rows(input_file, output_file, error_report_file)

# Visualization
visualize_etl_pipeline(raw_file, cleaned_file, validated_file, row_validated_file, output_dir)
```

## 📊 Output Files

### Cleaned Data
- `zhaopin_data_phone_cleaned.csv` - All rows with standardized data

### Validated Data
- `zhaopin_data_phone_validated.csv` - Valid rows only (624,608)
- `zhaopin_data_*_invalid_garbage.csv` - Invalid entries for review

### Duplicate Analysis
- `unique_id_card_phone_email.csv` - Unique by ID+phone+email (383,005)
- `unique_name_birthday_email.csv` - Unique by name+birthday+email (383,201)
- `duplicates_*.csv` - Duplicate records for review

### Row-Level Validation
- `zhaopin_data_row_validated.csv` - Rows passing all rules (623,522)
- `zhaopin_data_row_validation_errors.csv` - Error report with categorized issues

### Visualizations
- `01_data_loss_funnel.png` - Pipeline retention analysis
- `02_field_completeness.png` - Field-by-field quality comparison
- `03_quality_score.png` - Quality score progression
- `04_processing_summary.png` - Comprehensive dashboard

## 🔧 Configuration

All configuration is handled through function parameters. Key customizable options:

- **Email validation**: RFC pattern customization
- **Name validation**: `min_length` parameter (default: 2)
- **Birthday validation**: Year range (default: 1920-current_year-16)
- **Phone validation**: Digit range (default: 7-15)
- **Row validation**: Business rule thresholds

## 📋 Error Categories

Row-level validation identifies these error types:
- `missing_contact` - No email or phone
- `missing_identifier` - No ID card or name+birthday
- `name_too_short` - Less than 2 characters
- `age_invalid` - Less than 16 years old
- `inconsistent_age` - ID card and birthday mismatch
- `insufficient_data` - Less than 3 non-empty fields
- `suspicious_pattern` - Repeating digits in phone

## 💡 Usage Examples

### Basic Pipeline Run
```python
# Clean data
df_cleaned = clean_phone_column('datasets/raw/zhaopinDB-2019.csv', 
                                 'datasets/processed/cleaned.csv')

# Validate data
df_validated = validate_phone_column('datasets/processed/cleaned.csv',
                                      'datasets/processed/validated.csv',
                                      'datasets/garbage/invalid.csv')

# Check duplicates
results = check_duplicates('datasets/processed/validated.csv',
                           'datasets/processed')

# Row-level validation
row_results = validate_rows('datasets/processed/validated.csv',
                            'datasets/processed/row_validated.csv',
                            'datasets/processed/row_errors.csv')

# Visualize results
viz_results = visualize_etl_pipeline(
    'datasets/raw/zhaopinDB-2019.csv',
    'datasets/processed/cleaned.csv',
    'datasets/processed/validated.csv',
    'datasets/processed/row_validated.csv',
    'datasets/processed'
)
```

## 🔐 Data Privacy

This project processes personal information. When using this pipeline:
- Ensure compliance with local data protection regulations (GDPR, CCPA, etc.)
- Handle invalid/garbage files with personally identifiable information securely
- Consider implementing data anonymization for sensitive fields
- Implement proper access controls for processed datasets

## 📄 License

This project is licensed under the MIT License - see LICENSE file for details.

## 🤝 Contributing

Contributions are welcome! Please:
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit your changes (`git commit -am 'Add improvement'`)
4. Push to the branch (`git push origin feature/improvement`)
5. Create a Pull Request

## 📧 Contact

For questions, issues, or suggestions, please open an issue on GitHub.

## 📚 References

- [RFC 5321 - Email Format](https://tools.ietf.org/html/rfc5321)
- [Chinese ID Card Format](https://en.wikipedia.org/wiki/Chinese_national_identification_number)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Jupyter Notebook](https://jupyter.org/)

## 🎓 Learning Resources

This project demonstrates:
- ETL pipeline design and implementation
- Data cleaning and validation techniques
- Handling multilingual (Latin + CJK) text data
- Business logic validation
- Data quality assessment
- Visualization and reporting
- Duplicate detection strategies

---

**Last Updated**: February 5, 2026
**Status**: Production Ready
**Python Version**: 3.7+
