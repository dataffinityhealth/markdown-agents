## 1 · Field Discovery & Selection
The agent **must first inspect** a JSON manifest file (e.g., `python/docs/quality_control/field_names.txt`) that lists **every raw column name** in the data source.  The goal of this phase is to determine which fields are needed for quality‑control (QC) without human hard‑coding.

### 1.1 Load
1. Read the JSON array of field names.

### 1.2 Classify fields
Carefully review the field names and extract the fields that will be required to create our derived variables in step 2 - also note that there are many treatments, so we will likely need treatment start & stop dates for each treatment (potentially among others).

### 1.3 Select minimal QC set
From the classified list choose:
* **Date fields needed for four intervals**
    * `symptom_onset_date`
    * `diagnosis_date`
    * `first_visit_date`
    * `treatment_start_date` (earliest of all treatment starts)
* **Required identifier fields**
    * `patient_id`
* **Required status fields**
    * `current_therapy_status` (CRITICAL - "what therapy are they on" is REQUIRED)
    * `living_status`
    * `date_of_birth` (REQUIRED field)
    * `date_of_death`
* **All treatment start/stop/dose fields** for sequencing analysis

### 1.4 Output "Proposed Field Map with Rationale"
Generate a YAML block that includes reasoning:
```yaml
field_map:
  # Identifiers
  patient_id: 
    raw_column: "Patient ID"
    reason: "Primary identifier required for all QC reporting"
    
  # Core date fields for intervals
  symptom_onset_date:
    raw_column: "Date of Symptom Onset" 
    reason: "Core date for calculating disease progression intervals"
    alternatives_considered: ["First Symptom Date", "Initial Presentation Date"]
    
  diagnosis_date:
    raw_column: "Date of Diagnosis"
    reason: "Key milestone for interval calculations"
    
  first_visit_date:
    raw_column: "Date of Visit"
    reason: "Treatment timeline reference point"
    note: "Need logic to identify FIRST visit from multiple"
    
  treatment_start_date:
    raw_column: "[Calculated - earliest treatment start]"
    reason: "Required for interval calculations"
    note: "Compute from all treatment start dates"
    
  # Required status fields
  current_therapy_status:
    raw_columns: ["CURRENT AL-directed therapy", "CURRENT ATTR-directed therapy"]
    reason: "CRITICAL REQUIRED field - 'what therapy are they on'"
    severity: "Missing this = CRITICAL flag"
    
  date_of_birth:
    raw_column: "Year and Month of Birth"
    reason: "Preferred for age calculations (not required due to high missing rate)"
    
  date_of_death:
    raw_column: "Date of Death"
    reason: "Critical for data validity"
    note: "May contain partial dates (e.g., '2024')"
    
  living_status:
    raw_column: "Living Status"
    reason: "Must be consistent with date of death"
    
  # All treatment fields (handle case variations)
  treatments:
    note: "Include ALL start/stop/dose/discontinued fields"
    case_sensitivity: "Watch for case variations in treatment names"
    proxy_dates: "Use visit date when treatment dates missing"
    example_structure:
      treatment_name:
        start: ["Treatment Start Date", "treatment start date"]
        stop: ["Treatment Stop Date", "treatment stop date"]
        dose: ["Treatment Dose", "treatment dose"]
        discontinued: ["Treatment discontinued?"]
```
The rest of the pipeline should reference the **logical** names (left column); raw names are resolved through this map.

### 1.5 · AI-Suggested Quality Control Rules

Based on the discovered fields, suggest additional QC rules for expert review:

#### Treatment-Related Rules
For each treatment field found (e.g., tafamidis_start_date, diflunisal_dose):
- **Dosage Range Check**: Verify doses are within standard ranges
- **Duration Check**: Flag treatments lasting >2 years or <30 days  
- **Overlap Detection**: Identify concurrent treatments that may conflict

#### Lab Value Rules
For each lab/measurement field found:
- **Physiological Range**: Flag impossible values (e.g., negative weight)
- **Rate of Change**: Flag dramatic changes between visits
- **Missing Critical Labs**: Flag if key labs missing at baseline

#### Date Sequence Rules
Beyond the basic 4 intervals, check:
- Treatment must start after diagnosis
- Death date must be after all other dates
- Visit dates should be in chronological order

**[EXPERT REVIEW REQUIRED: Please approve/modify these suggested rules before implementation]**

---

## 2 · Derived Variables & Descriptive Statistics

### 2.1 Required Interval Calculations (IN DAYS)
| Derived Variable              | Formula                                   | Notes |
| ----------------------------- | ----------------------------------------- | ------|
| `onset_to_diagnosis_days`     | `diagnosis_date – symptom_onset_date`     | Flag if negative for symptomatic patients |
| `diagnosis_to_visit_days`     | `first_visit_date – diagnosis_date`       | Flag if negative |
| `diagnosis_to_treatment_days` | `treatment_start_date – diagnosis_date`   | Flag if negative (treatment before diagnosis) |
| `visit_to_treatment_days`     | `treatment_start_date – first_visit_date` | Flag if negative |

**IMPORTANT**: All intervals must be calculated in DAYS, not years.

### 2.2 Statistical Measures (REQUIRED for each interval)
After deriving, the agent **must** calculate and report for each numeric/interval column:

- **mean** (in days and years)
- **median** (in days and years)
- **standard deviation** (in days)
- **min** (in days)
- **max** (in days)
- **count** of records with data
- **count and percentage** of records outside ± 2 SD

### 2.3 Outlier Detection
Flag any value that is:
- **Outside ± 2 standard deviations** from the mean
- **Below 0** (negative intervals are logically impossible)
- **Above reasonable thresholds** (e.g., >10 years for onset to diagnosis)

---

## 3 · Quality Control Rules (Detailed)

### Rule Template:
**Rule ID**: [UNIQUE_ID]  
**Rule Name**: [Descriptive name]  
**Applied To**: [field names]  
**Logic**: [precise condition in pseudo-code]  
**Implementation Notes**: [specific guidance for programmer]  
**Severity**: [Critical/Major/Minor]  
**Action**: [Flag record / Exclude from analysis / Warning only]

### Core Chronology Rules:

**Rule ID**: CHR_001  
**Rule Name**: Negative Time Intervals  
**Applied To**: onset_to_diagnosis_days, diagnosis_to_visit_days, diagnosis_to_treatment_days, visit_to_treatment_days  
**Logic**: IF (interval_value < 0) THEN flag_record  
**Implementation Notes**: Calculate as (later_date - earlier_date). Handle nulls by skipping check.  
**Severity**: Critical  
**Action**: Flag record for manual review  

**Rule ID**: CHR_002  
**Rule Name**: Symptomatic with Negative Onset to Diagnosis  
**Applied To**: onset_to_diagnosis_days  
**Logic**: IF (onset_to_diagnosis_days < 0 AND is_symptomatic = true) THEN flag_record  
**Implementation Notes**: Only apply when patient has symptomatic flag set  
**Severity**: Critical  
**Action**: Flag for data correction  

### Statistical Outlier Rules:

**Rule ID**: STAT_001  
**Rule Name**: Statistical Outlier Detection (2 SD)  
**Applied To**: All derived interval fields  
**Logic**: IF (value < (mean - 2*std)) OR (value > (mean + 2*std)) THEN flag_record  
**Implementation Notes**: Calculate mean/std excluding nulls and previously flagged records  
**Severity**: Major  
**Action**: Flag for review but include in analysis

### Required Field Rules:

**Rule ID**: REQ_001  
**Rule Name**: Missing Current Therapy Status  
**Applied To**: CURRENT AL-directed therapy, CURRENT ATTR-directed therapy  
**Logic**: IF (has_any_treatment_history AND current_therapy_status IS NULL) THEN flag_record  
**Implementation Notes**: "What therapy are they on" is a REQUIRED question  
**Severity**: Critical  
**Action**: Flag record - cannot proceed without this information

**Rule ID**: REQ_002  
**Rule Name**: Missing Date of Birth  
**Applied To**: Year and Month of Birth  
**Logic**: IF (date_of_birth IS NULL) THEN flag_record  
**Implementation Notes**: Preferred field but not blocking due to high missing rate  
**Severity**: Warning  
**Action**: Flag for data completion when possible

### Data Consistency Rules:

**Rule ID**: CONS_001  
**Rule Name**: Treatment Before Diagnosis  
**Applied To**: All treatment start dates vs diagnosis date  
**Logic**: IF (any_treatment_start < diagnosis_date) THEN flag_record  
**Implementation Notes**: Check all treatments, not just primary  
**Severity**: Critical  
**Action**: Flag for immediate review

**Rule ID**: CONS_002  
**Rule Name**: Death Date Status Mismatch  
**Applied To**: Living Status vs Date of Death  
**Logic**: IF ((living_status != 'Deceased' AND date_of_death IS NOT NULL) OR (living_status = 'Deceased' AND date_of_death IS NULL)) THEN flag_record  
**Implementation Notes**: Handle partial dates (e.g., "2024" only)  
**Severity**: Critical  
**Action**: Verify status and complete date

---

## 4 · Expert Extension Block ✎
*Add rules below to introduce new disease‑specific or regulatory rules.*

### Custom Rule Example:

**Rule ID**: CUST_001  
**Rule Name**: Drug Combination Anomaly  
**Applied To**: tafamidis_flag, vutrisiran_flag  
**Logic**: IF (tafamidis_flag = true AND vutrisiran_flag = true) THEN flag_record  
**Implementation Notes**: Check if both treatment flags are set to true simultaneously  
**Severity**: Major  
**Action**: Flag for clinical review  

---

## 4.5 · Implementation Guide for Programmer

### Step-by-Step Implementation:

1. **Data Loading**
   - Load only mapped fields from field_map
   - **Handle case sensitivity**: Create mapping for field variations
   - Preserve original values before any transformations
   - Log any parsing errors (especially for dates)
   - **Handle partial dates**: Support year-only or month-year formats

2. **Derived Variable Calculation**
   ```python
   # MUST be in DAYS, not years
   onset_to_diagnosis_days = (diagnosis_date - symptom_onset_date).days
   diagnosis_to_visit_days = (first_visit_date - diagnosis_date).days
   diagnosis_to_treatment_days = (treatment_start_date - diagnosis_date).days
   visit_to_treatment_days = (treatment_start_date - first_visit_date).days
   
   # treatment_start_date = earliest of ALL treatment starts
   # Handle nulls: mark as "Not Applicable" rather than 0
   ```

3. **Statistical Calculations**
   ```python
   # For each interval:
   mean = interval_series.mean()
   median = interval_series.median()
   std = interval_series.std()
   outliers = (interval_series < mean - 2*std) | (interval_series > mean + 2*std)
   ```

4. **Proxy Date Handling**
   - When treatment dates are missing, use visit date as proxy
   - Document all proxy usage in output report
   - Flag these records with "proxy_date_used" indicator

5. **Rule Application Order**
   - Apply Critical rules first (may exclude records)
   - Then Major rules (flag but keep)  
   - Finally Minor rules (informational)

6. **Output Requirements**
   - Create flag columns: `flag_[RULE_ID]` (boolean)
   - Create reason columns: `reason_[RULE_ID]` (text)
   - Create `outlier_[interval_name]` columns for 2SD flags
   - Include all patient identifiers (primary and secondary if available)
   - Preserve all intermediate calculations for audit
   - Create treatment timeline for each patient

---

## 5 · Output Report Schema (Enhanced)
The agent should output a comprehensive Markdown report with these sections and save it to the specified location:

### File Saving Instructions:
- Save the report to: `.claude/workplans/quality_control/qc_plan[n].md`
- Where `[n]` starts at 1 for the first report
- If `qc_plan1.md` exists, save as `qc_plan2.md`, etc.
- Check existing files in the directory to determine the next version number
- Create the directory structure if it doesn't exist

### Executive Summary
- Total records analyzed: X
- Records with any flag: Y (Z%)
- Critical issues requiring immediate review: N

### 1. Run Metadata
- Timestamp: [datetime]
- Data file: [filename]
- Total records: [count]
- Fields analyzed: [list]

### 2. Interval Statistics (REQUIRED FORMAT)
| Derived Variable | Mean (days) | Mean (years) | Median (days) | Median (years) | Std Dev | Min | Max | Records with Data | Outside 2SD | % Outside 2SD |
|-----------------|-------------|--------------|---------------|----------------|---------|-----|-----|-------------------|-------------|---------------|
| onset_to_diagnosis_days | X | X/365.25 | Y | Y/365.25 | Z | A | B | C | D | E% |
| diagnosis_to_visit_days | X | X/365.25 | Y | Y/365.25 | Z | A | B | C | D | E% |
| diagnosis_to_treatment_days | X | X/365.25 | Y | Y/365.25 | Z | A | B | C | D | E% |
| visit_to_treatment_days | X | X/365.25 | Y | Y/365.25 | Z | A | B | C | D | E% |

### 3. Rule Application Results
| Rule ID | Rule Name | Records Flagged | % of Total | Sample Patient IDs |
|---------|-----------|----------------|------------|-------------------|
| CHR_001 | Negative Intervals | 45 | 2.3% | PT001, PT234, ... |

### 4. Detailed Flag Report
For each flagged record, show:
- Patient ID
- Rule(s) triggered
- Relevant field values
- Calculated values that triggered flag
- Suggested action

### 4.1 Patient-Specific Issues Table
| Patient ID | Issue Type | Details | Action Required |
|------------|------------|---------|-----------------|
| Example: PT-001 | Missing Required Field | Current therapy status blank | Contact for update |
| Example: PT-002 | Chronology Error | Treatment predates diagnosis by 6 months | Verify timeline |
| Example: PT-003 | Statistical Outlier | Onset to diagnosis: 4500 days (>2SD) | Review case history |

### 4.2 Treatment Timeline Report
For patients with multiple treatments or sequencing issues:
```
Patient ID: [ID]
Timeline:
2018-03: Treatment_A START
2019-06: Treatment_B START [FLAG: Concurrent therapies]
2019-08: Treatment_A STOP
2020-01: Treatment_B STOP
2020-02: Treatment_C START
Current Status: [From CURRENT therapy fields]
Issues: [Overlapping treatments, Missing current status]
```

### 5. AI-Suggested Rules Pending Review
[List all suggested rules from Section 1.5 with rationale]
**[REQUIRES EXPERT APPROVAL BEFORE IMPLEMENTATION]**

### 6. Implementation Verification Checklist
- [ ] All date fields parsed correctly
- [ ] Derived variables match manual calculations
- [ ] Rule logic implemented as specified
- [ ] Test cases pass validation
- [ ] Performance acceptable for full dataset

### 7. Expert Notes
[Space for expert to add custom rules or modifications]

---

### Implementation Hints for the Agent
* **Step 0 = Field discovery (Section 1) before any QC logic.**
* **CRITICAL**: Include all available patient identifiers in outputs
* **CRITICAL**: Current therapy status fields are REQUIRED - flag if missing
* **CRITICAL**: Calculate all intervals in DAYS, not years (display both in report)
* **CRITICAL**: Calculate and report mean, median, SD, min, max for ALL intervals
* **CRITICAL**: Flag all values outside ± 2 standard deviations
* After field map is confirmed, load only the required columns into memory.
* Handle case variations with case-insensitive matching
* Support partial dates (year-only, month-year formats)
* Use proxy dates (visit date) when treatment dates missing - document this
* Compute derived variables with pandas or equivalent, **not** SQL string math—date handling matters.
* Keep raw data immutable; write derived columns and flags to a separate dataframe before exporting.
* Build the report directly from the final dataframe to avoid drift.
* Generate AI-suggested rules based on discovered fields for expert review.
* Create treatment timelines showing sequencing for each patient
* **IMPORTANT: Save the output report to `.claude/workplans/quality_control/qc_plan[n].md` with proper versioning**

---

## 6 · Expert Review & Iteration

After initial run, the expert should:
1. Review AI-suggested rules from Section 1.5
2. Validate field mappings and rationale
3. Adjust rule thresholds if needed
4. Add domain-specific rules missed by AI
5. Approve/reject each suggested rule

The agent can then re-run with approved modifications before final handoff to programmer.

---

**Next actions**

1. Supply the agent with the JSON manifest of raw field names.
2. Review the "Proposed Field Map with Rationale" and AI-suggested rules.
3. Approve/modify suggested rules based on clinical expertise.
4. Re‑run with confirmed map and approved rules to execute full QC pipeline.
5. Hand off final report to programmer for implementation.

