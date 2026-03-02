# HAZARD ANALYSIS STANDARD

## HAZOP and LOPA for Industrial Control Systems

**Document ID:** HA-STD-001  
**Revision:** DRAFT
**Status:** Issued for Internal Governance

---

# Table of Contents

1. Purpose and Scope
    
2. Standards References
    
3. Definitions and Terminology
    
4. Numbering and Identification
    
5. Hazard Analysis Table Structure
    
6. HAZOP Methodology
    
7. Risk Assessment Methods — SIL Path and PL Path
    
8. Hazard Analysis Document Structure
    
9. Lifecycle Traceability
    
10. Lifecycle Governance and Review
    
11. Risk Assessment Tools and Tolerable Risk Framework
    
12. Implementation Checklist
    
13. Document Information
    

---

# 1. Purpose and Scope

## 1.1 Purpose

This standard defines the required methodology for:

- Identifying hazardous scenarios
    
- Evaluating risk
    
- Determining whether additional risk reduction is required
    
- Assigning integrity targets (SIL or PLr)
    
- Establishing traceability from hazard to implementation
    

Hazard Analysis (HA):

- Defines required protective behavior
    
- Assigns required risk reduction performance
    
- Does **not** define implementation architecture
    

Architecture, hardware selection, diagnostic strategy, and proof testing are defined in the SRS and downstream lifecycle documents.

---

## 1.2 Scope

This standard governs:

- HAZOP execution
    
- Risk matrix application
    
- LOPA execution
    
- ISO 13849 risk graph application
    
- Safety Function identification
    
- Integrity target determination
    
- Traceability to SRS
    

This standard applies to:

- Process systems
    
- Mechanical motion systems
    
- Electrical systems
    
- Control logic systems
    
- Hybrid industrial systems
    

The methodology is energy-domain neutral and not limited to chemical process industries.

---

# 2. Standards References

|Standard|Application|
|---|---|
|IEC 61511|Process sector SIL lifecycle|
|IEC 61508|Functional safety framework|
|IEC 62061|Machinery SIL path|
|ISO 13849-1|Machinery PL path|
|ISO 13849-2|Validation of PL systems|
|IEC 61882|HAZOP methodology|
|IEC 31010|Risk assessment techniques|

This standard implements hazard identification and integrity determination phases consistent with IEC 61511 Clauses 8 and 9.

---

# 3. Definitions and Terminology

(Full definitions retained — Hazard, Hazardous Event, IPL, SIF, SIS, SIL, PLr, TMEL, etc.)

---

## 3.2 Demand Mode Classification

Each Safety Function shall be classified during HA as:

- **Low Demand Mode** (≤ 1 demand/year)
    
- **High Demand Mode** (> 1 demand/year)
    
- **Continuous Mode**
    

Integrity metric:

- PFDavg (low demand)
    
- PFHd (high/continuous)
    

Demand mode selection affects:

- SIL calculation
    
- Proof test requirements
    
- Architecture constraints
    

---

## 3.3 SIL Definitions

### Low Demand Mode

|SIL|PFDavg|
|---|---|
|SIL 1|≥10⁻² to <10⁻¹|
|SIL 2|≥10⁻³ to <10⁻²|
|SIL 3|≥10⁻⁴ to <10⁻³|

SIL 4 not permitted under IEC 61511.

---

### High Demand / Continuous Mode

|SIL|PFHd|
|---|---|
|SIL 1|≥10⁻⁶ to <10⁻⁵|
|SIL 2|≥10⁻⁷ to <10⁻⁶|
|SIL 3|≥10⁻⁸ to <10⁻⁷|

---

## 3.4 PL Definitions (ISO 13849)

|PL|PFHd|
|---|---|
|PLa|≥10⁻⁵ to <10⁻⁴|
|PLb|≥3×10⁻⁶ to <10⁻⁵|
|PLc|≥10⁻⁶ to <3×10⁻⁶|
|PLd|≥10⁻⁷ to <10⁻⁶|
|PLe|≥10⁻⁸ to <10⁻⁷|

PL and SIL shall not be interchanged without recalculation.

---

# 4. Numbering and Identification

## 4.1 Node Identifier

Format:

HA-XXX-NNN

Represents a defined system node.

Immutable.

---

## 4.2 Hazard Analysis Row Identifier

Format:

HA-XXX-NNN-R##

Each Hazard Analysis Row represents:

> One deviation + one initiating cause + one consequence + one risk decision.

Atomic structure is mandatory to preserve traceability.

Rows are never renumbered.

---

## 4.3 Safety Function Identifier

Format:

SF-XXX-NNN

Assigned when additional risk reduction is required.

Multiple HA Rows may reference the same SF.

Integrity target governed by most demanding contributing scenario.

---

# 5. Hazard Analysis Table Structure

Each HA Row contains five structured sections.

---

## Section A — Scenario Definition (HAZOP Core)

- HA Row ID
    
- Node ID
    
- Parameter
    
- Guideword / Deviation
    
- Operating Mode
    
- Initiating Cause
    
- Enabling Conditions
    
- Consequence (unmitigated)
    
- Existing Safeguards
    

The deviation is meaningful only relative to design intent defined in the Functional Requirements Specification.

---

## Section B — Risk Evaluation Core

- Severity Category
    
- Risk Evaluation Method
    
- Initial Risk Result
    
- Additional Risk Reduction Required?
    

RPN methodology is prohibited.

---

## Section C — LOPA Extension (SIL Path)

If SIL path selected:

- Initiating Event Frequency
    
- Conditional Modifiers
    
- Credited IPLs
    
- IPL PFD values
    
- Intermediate Frequency
    
- TMEL
    
- Required SIS PFD
    
- Required SIL
    

---

## Section D — ISO 13849 Extension (PL Path)

If PL path selected:

- S
    
- F
    
- P
    
- Required PLr
    

---

## Section E — Mitigation and Traceability

Each HA Row requiring mitigation shall assign exactly one:

**Primary Risk Reduction Measure (PRRM)**

Identifier:

- SF-XXX-NNN (instrumented)
    
- M-XXX-NNN (non-instrumented)
    

Integrity target and SRS linkage recorded.

---

# 6. HAZOP Methodology

HAZOP is deviation-based and intent-based.

It applies to:

- Pressure systems
    
- Motion systems
    
- Electrical systems
    
- Logical sequencing systems
    

The methodology is independent of energy domain.

---

## 6.1 Node Definition

Nodes are defined by:

- Equipment boundaries
    
- Functional transitions
    
- Energy changes
    
- Control domain changes
    

Each node must declare:

- Design intent
    
- Boundaries
    
- Operating modes
    

---

## 6.2 Guidewords

Standard guidewords per IEC 61882 shall be applied systematically.

Deviations shall not be silently skipped.

---

## 6.3 Consequence Assessment

Two-stage assessment:

1. Without safeguards
    
2. With existing safeguards
    

Severity classification shall reference corporate criteria.

---

## 6.4 Safeguard Identification

Safeguards may be:

- Inherent design
    
- BPCS
    
- Mechanical protection
    
- Detection systems
    
- SIS
    
- Administrative
    

Administrative controls alone are not IPLs under IEC 61511.

---

# 7. Risk Assessment Methods — SIL Path and PL Path

## 7.0 Method Selection

The governing standard shall be declared per HA Row.

SIL and PL shall not be mixed within one safety function.

---

# 7A. PL Path — ISO 13849

PLr determined using risk graph:

- S (Severity)
    
- F (Frequency)
    
- P (Avoidance)
    

Output: PLr.

No LOPA required.

---

# 7B. SIL Path — LOPA

LOPA quantifies the risk gap.

---

## 7B.1 Concept of Credit

A **credit** is quantified risk reduction assigned to an IPL.

Credit requires:

1. Independence
    
2. Dependability
    
3. Auditability
    

Improper credit assignment reduces required SIL artificially.

Each credited IPL multiplies risk reduction.

Credit is not acknowledgment of existence — it is assignment of performance value.

---

## 7B.2 Mitigated Frequency

f_intermediate =  
f_initiating × C_modifiers × Π(PFD_IPLs)

---

## 7B.3 Required SIS PFD

If:

f_intermediate > TMEL

Required SIS PFD = TMEL / f_intermediate

SIL assigned based on required PFD.

---

## 7B.4 Concept of the SIS

SIS = Sensors + Logic Solver + Final Elements.

LOPA determines required performance.

Architecture defined downstream.

One SIS may implement multiple SIFs.

Each SIF has independent HA traceability.

---

# 8. Hazard Analysis Document Structure

Project-level document.

Required sections:

1. Cover Page
    
2. Executive Summary
    
3. Study Basis
    
4. HAZOP Worksheets
    
5. LOPA Worksheets
    
6. Safety Function Register
    
7. Action Item Register
    
8. Appendices
    

HA defines required performance.  
SRS defines implementation.

---

# 9. Lifecycle Traceability

Traceability chain:

HA Row  
↓  
SF  
↓  
SRS  
↓  
Implementation  
↓  
FMEA  
↓  
Validation  
↓  
Proof Test

Changes affecting integrity require HA review.

---

# 10. Lifecycle Governance and Review

HA shall be:

- Approved before commissioning
    
- Reviewed on MOC
    
- Reviewed after incident
    
- Revalidated ≤5 years
    

Revalidation shall review:

- Initiating frequencies
    
- IPL assumptions
    
- TMEL
    
- Assigned integrity targets
    

---

# 11. Risk Assessment Tools and Tolerable Risk Framework

## 11.1 Risk Matrix (Screening Tool)

5×5 qualitative matrix.

Used for initial ranking only.

Does not assign SIL or PLr.

---

## 11.2 Risk Ranking Actions

|Rank|Action|
|---|---|
|LOW|Acceptable|
|MEDIUM|ALARP demonstration|
|HIGH|Risk reduction required|
|VERY HIGH|Immediate mitigation|

---

## 11.3 Tolerable Risk Criteria Governance

Tolerable risk criteria:

- Defined by management
    
- Approved prior to HA
    
- Used to define TMEL
    
- Not adjustable by HA team
    

ALARP principle applies.

Risk shall be reduced until further reduction is grossly disproportionate to benefit gained.

---

# 12. Implementation Checklist

(Full pre-study, study, LOPA, post-study, and downstream integration checklist retained.)