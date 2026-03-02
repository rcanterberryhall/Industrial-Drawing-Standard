# Safety Requirements Specification Standard
## SRS Methodology for Safety Functions (SIL + PLr)

**Status:** Draft
**Scope:** Methodology for producing a Safety Requirements Specification (SRS) for industrial control systems. Defines the one-per-project SRS document structure, SF entry format, and all reliability calculation methods (PFDavg, SIL verification, CCF/beta analysis) used to design safety instrumented functions to their required SIL target.

---

## Table of Contents

1. [Purpose and Scope](#1-purpose-and-scope)
2. [Standards References](#2-standards-references)
3. [Definitions and Terminology](#3-definitions-and-terminology)
4. [Numbering and Identification](#4-numbering-and-identification)
5. [SRS Entry Structure](#5-srs-entry-structure)
6. [Reliability Calculations](#6-reliability-calculations)
7. [Traceability](#7-traceability)
8. [Lifecycle and Review](#8-lifecycle-and-review)
9. [Implementation Checklist](#9-implementation-checklist)

---

# # 1. Purpose and Scope

## 1.1 Purpose

This standard defines the required structure and methodology for producing a **Safety Requirements Specification (SRS)** within the Integrated Industrial System Lifecycle Framework.

The SRS is the project-level authority document that defines:

- Required protective behavior for each Safety Function (`SF-XXX-NNN`)
    
- Required integrity target (SIL or PLr)
    
- Governing standard
    
- Verification metric and calculation pathway
    
- Credited assumptions used in integrity verification
    
- Traceability to Hazard Analysis and downstream implementation
    

Hazard Analysis assigns integrity targets and identifies required Safety Functions.  
The SRS translates those determinations into explicit, testable safety requirements.

---

## 1.2 Scope

This standard governs:

- The structure of the project SRS document
    
- Required content for each Safety Function entry
    
- Integrity verification methodology (SIL and PL pathways)
    
- Declaration and governance of integrity assumptions
    
- CD / PD / DD maturity expectations
    
- Traceability requirements
    

This standard applies to Safety Functions governed by:

- IEC 61511
    
- IEC 62061
    
- ISO 13849
    

Each Safety Function declares its governing standard and uses the corresponding verification pathway.

---

## 1.3 Position Within the Lifecycle

Within the lifecycle authority structure:

- The Functional Requirements Specification (FRS) defines intended system behavior.
    
- Hazard Analysis identifies hazardous scenarios and assigns integrity targets.
    
- The SRS defines required protective behavior and integrity performance.
    
- Architecture and implementation satisfy both FRS and SRS.
    
- FMEA evaluates failure behavior and confirms integrity assumptions.
    
- FAT/SAT validate implemented behavior against requirements.
    

The SRS establishes the safety requirements that architecture and implementation must satisfy.

---

## 1.4 Design Principles

### 1.4.1 Protective Behavior Definition

Each Safety Function entry shall define:

- Triggering condition
    
- Required protective action
    
- Safe state
    
- Reset philosophy
    
- Bypass philosophy (if permitted)
    
- Required response time
    
- Voting/category intent at the requirement level
    

Protective behavior shall be clear, complete, and testable.

---

### 1.4.2 Integrity Definition

Each Safety Function entry shall declare:

- Governing standard
    
- Demand mode (if SIL path)
    
- Integrity target (SIL or PLr)
    
- Verification metric:
    
    - PFDavg (low-demand SIL)
        
    - PFH (high/continuous SIL)
        
    - PFHd (PL path)
        
- Calculation methodology reference
    
- Credited assumptions (e.g., proof test interval, MTTR, mission time, CCF assumptions)
    

Integrity targets and credited assumptions are controlled elements of the SRS.

---

### 1.4.3 Lifecycle Maturity

The SRS is a single, living project document that matures across:

- Concept Design (CD)
    
- Preliminary Design (PD)
    
- Detailed Design (DD)
    

At CD:

- Safety Functions identified
    
- Integrity targets assigned
    
- Functional protective intent defined
    

At PD:

- Verification methodology defined
    
- Preliminary integrity calculations complete
    
- Credited assumptions declared
    

At DD:

- Final hardware selected
    
- Final integrity verification complete
    
- Assumptions confirmed against detailed design
    

The SRS remains the governing reference for safety requirements throughout the lifecycle.

---

# 2. Standards References

This standard implements safety requirements specification practices consistent with the following recognized international standards.

Only the standards directly governing safety requirements definition and integrity verification are listed here. The complete master list of referenced standards across the lifecycle is maintained in the Safety Documentation Standard

00_Safety_Documentation_Standard

.

---

## 2.1 Functional Safety — SIL Path

|Standard|Title|Application Within This Standard|
|---|---|---|
|IEC 61511 (Parts 1–3)|Functional safety — Safety instrumented systems for the process industry sector|Primary reference for Safety Requirements Specification content and lifecycle alignment|
|IEC 61508 (Parts 1–7)|Functional safety of E/E/PE safety-related systems|SIL integrity framework, architectural constraints, PFDavg and PFH calculation basis|
|IEC 62061|Safety of machinery — Functional safety of safety-related control systems|SIL-based safety functions for machinery applications|

---

## 2.2 Functional Safety — PL Path

|Standard|Title|Application Within This Standard|
|---|---|---|
|ISO 13849-1|Safety of machinery — Safety-related parts of control systems — Part 1: General principles for design|PL framework, Categories (B–4), MTTFd, DCavg, achieved PL determination|
|ISO 13849-2|Safety of machinery — Safety-related parts of control systems — Part 2: Validation|Validation methodology for PL-path safety functions|

---

## 2.3 Hazard Analysis Interface

|Standard|Title|Application Within This Standard|
|---|---|---|
|IEC 61882|Hazard and operability studies (HAZOP studies) — Application guide|Hazard identification methodology upstream of SRS|
|IEC 31010|Risk management — Risk assessment techniques|Risk assessment framework supporting HA|

---

## 2.4 Integrity Terminology

Integrity metrics used within this standard are defined by the governing pathway:

- **Low-demand SIL:** PFDavg
    
- **High-demand / Continuous SIL:** PFH
    
- **PL Path (ISO 13849):** PFHd
    

Terminology shall remain consistent within each Safety Function entry and shall not mix SIL and PL pathways.
---

# 3. Definitions and Terminology

Terms not explicitly defined in this section shall carry the meaning assigned in the Hazard Analysis Standard and applicable governing standards.

---

## 3.1 Safety Function (SF)

A **Safety Function** is a defined protective function required to reduce risk to a tolerable level, identified during Hazard Analysis and assigned an integrity target.

Each Safety Function:

- Is uniquely identified as `SF-XXX-NNN`
    
- Is traceable to one or more Hazard Analysis rows
    
- Declares a governing standard (IEC 61511, IEC 62061, or ISO 13849)
    
- Declares an integrity target (SIL or PLr)
    

The SRS contains one entry per Safety Function.

---

## 3.2 Safety Instrumented Function (SIF)

A **Safety Instrumented Function (SIF)** is a Safety Function implemented using sensors, logic solver, and final elements, typically under the SIL pathway.

A SIF is a subset of Safety Functions.  
Not all Safety Functions are SIFs (e.g., certain PL-path implementations).

Where the SIL pathway is used, the terms Safety Function and SIF may coincide in practice; however, integrity verification requirements are governed by the declared pathway.

---

## 3.3 Governing Standard

The **Governing Standard** is the functional safety standard under which the Safety Function’s integrity target is assigned and verified.

Examples:

- IEC 61511 — Process sector SIL
    
- IEC 62061 — Machinery SIL
    
- ISO 13849 — Machinery PL pathway
    

Each Safety Function shall declare exactly one governing standard.

---

## 3.4 Integrity Target

The **Integrity Target** is the required level of risk reduction performance assigned during Hazard Analysis.

Depending on pathway, this is expressed as:

- SIL 1–3 (IEC 61511 / IEC 62061)
    
- PL a–e (ISO 13849)
    

The SRS does not determine the integrity target.  
It records and implements the target assigned by Hazard Analysis.

---

## 3.5 Demand Mode (SIL Path Only)

For SIL-path Safety Functions, demand mode classification is assigned during Hazard Analysis and governs the verification metric used.

Demand modes:

- Low Demand (≤ 1 demand/year)
    
- High Demand (> 1 demand/year)
    
- Continuous Mode
    

Verification metrics:

- Low Demand → PFDavg
    
- High Demand / Continuous → PFH
    

Demand mode selection affects:

- Calculation methodology
    
- Proof test considerations
    
- Architectural constraints
    

---

## 3.6 PFDavg

**Average Probability of Failure on Demand (PFDavg)**

Used for low-demand SIL-path Safety Functions.

Represents the average probability that the function will fail to respond correctly when demanded.

Target ranges are defined by IEC 61511 / IEC 61508.

---

## 3.7 PFH

**Probability of Dangerous Failure per Hour (PFH)**

Used for high-demand or continuous SIL-path Safety Functions.

Represents the dangerous failure rate per hour.

---

## 3.8 PFHd

**Probability of Dangerous Failure per Hour (PFHd)**

Used for PL-path Safety Functions under ISO 13849.

Although dimensionally similar to PFH, PFHd is calculated using ISO 13849 methodology and shall not be interchanged with SIL PFH without recalculation.

---

## 3.9 Dangerous Undetected (DU)

A **Dangerous Undetected (DU)** failure is a failure mode that:

- Prevents a Safety Function from performing its required protective action
    
- Is not revealed by automatic diagnostics
    

Design iteration during Preliminary Design shall eliminate designable DU.  
Residual inherent DU may remain and shall be accounted for in integrity verification.

---

## 3.10 Safe State

The **Safe State** is the defined system condition that achieves risk reduction when a Safety Function is activated.

The safe state shall be explicitly defined in each SRS entry and shall be consistent with Hazard Analysis consequences and assumptions.

---

## 3.11 Proof Test Interval (SIL Path Only)

The **Proof Test Interval (Tᵢ)** is the maximum time between periodic proof tests credited in PFDavg calculations for low-demand SIL Safety Functions.

The proof test interval:

- Is declared in the SRS
    
- Is used in integrity verification calculations
    
- Is validated downstream during detailed design
    
- Is governed under change management
    

Proof testing applies only where residual inherent DU exists.

---

## 3.12 Common Cause Failure (CCF)

**Common Cause Failure (CCF)** refers to failures that defeat redundancy due to shared cause mechanisms.

Where applicable, CCF assumptions (e.g., beta factor) shall be declared in the SRS and applied consistently in integrity verification.

---

## 3.13 Mission Time (PL Path)

For PL-path Safety Functions, **Mission Time** is the defined operational lifetime over which MTTFd and PFHd calculations are evaluated.

Mission time shall be declared within the SRS for PL-path entries.

---

# 4. Numbering and Identification

## 4.1 Document Identifier

The Safety Requirements Specification is a single, project-level authority document.

**Format:**

SRS-[ProjectCode]

Examples:

- `SRS-RefineryXYZ`
    
- `SRS-TerminalExpansion01`
    

The document identifier remains constant across revisions.  
Revisions do not alter the document ID.

---

## 4.2 Safety Function Identifier

Each Safety Function entry within the SRS shall use the identifier assigned during Hazard Analysis.

**Format:**

SF-XXX-NNN

|Component|Description|Example|
|---|---|---|
|`SF`|Safety Function prefix|SF|
|`XXX`|System abbreviation code|PRES|
|`NNN`|Sequential function number within system|001|

Example:

- `SF-PRES-001`
    

### Governance Rules

- Safety Function identifiers originate in the Hazard Analysis.
    
- The SRS shall not create new SF identifiers.
    
- Identifiers are immutable once issued.
    
- Multiple HA rows may reference a single SF.
    
- The most demanding integrity target governs the SF.
    

The SRS entry title shall match the exact SF identifier assigned in HA.

---

## 4.3 System Abbreviation Codes

System abbreviation codes (`XXX`) shall match those defined in the Hazard Analysis Standard

02_Hazard_Analysis_Standard

and used consistently across:

- Hazard Analysis (`HA-XXX-NNN`)
    
- Safety Requirements (`SF-XXX-NNN`)
    
- Functional Requirements (`FR-XXX-NNN`)
    
- Constraints (`CON-XXX-NNN`)
    
- FMEA entries
    
- Drawings
    
- RTM
    

System code divergence between lifecycle documents is prohibited.

The Hazard Analysis system code table is the master reference.

---

## 4.4 Hazard Traceability Reference

Each SRS entry shall reference one or more originating Hazard Analysis row identifiers.

**Format:**

HA-XXX-NNN-R##

Example:

- `HA-PRES-003-R02`
    

Where multiple HA rows reference the same Safety Function, all contributing rows shall be listed within the SRS entry.

Integrity targets and demand mode classifications shall match those recorded in HA.

---

## 4.5 Governing Standard Declaration

Each SRS entry shall declare exactly one governing standard:

- IEC 61511
    
- IEC 62061
    
- ISO 13849
    

The governing standard determines:

- Integrity target expression (SIL or PLr)
    
- Verification metric (PFDavg, PFH, or PFHd)
    
- Calculation methodology section
    
- Applicable architectural constraints
    

Mixing SIL and PL pathways within a single Safety Function is prohibited.

---

## 4.6 Integrity Metric Identifier

Each SRS entry shall explicitly declare its verification metric:

- `PFDavg` (low-demand SIL)
    
- `PFH` (high-demand / continuous SIL)
    
- `PFHd` (PL path)
    

Metric naming shall remain consistent throughout the entry and associated calculations.

PFH and PFHd shall not be interchanged.

---

## 4.7 Revision Governance

Safety Function identifiers shall never be renumbered or reused.

If a Safety Function is retired:

- It may be marked as inactive
    
- Its identifier shall not be reassigned
    
- Traceability records shall remain intact
    

If Hazard Analysis modifies an integrity target:

- The SRS entry shall be revised
    
- Revision history shall record the change
    
- Downstream artifacts (FMEA, calculations, proof test assumptions) shall be updated through formal change management
    

---

This locks Section 4 so that:

- HA is the identifier authority
    
- SRS cannot invent structure
    
- System codes cannot drift
    
- SIL vs PL separation is enforced
    
- Metric confusion is prevented
---

# 5. SRS Entry Structure

## 5.1 Principle

The Safety Requirements Specification is a single, project-level document containing one structured entry per Safety Function (`SF-XXX-NNN`).

Each entry shall:

- Be complete and self-contained
    
- Be traceable upstream to Hazard Analysis
    
- Be traceable downstream to implementation and validation
    
- Be structured consistently across all Safety Functions
    

The entry format intentionally mirrors the Functional Requirements entry structure to preserve lifecycle coherence, while containing safety-specific content.

---

## 5.2 Required Fields per Safety Function Entry

Each `SF-XXX-NNN` entry shall contain the following sections.

---

### 5.2.1 Header

|Field|Required Content|
|---|---|
|SF ID|`SF-XXX-NNN`|
|System|System/subsystem name|
|Governing Standard|IEC 61511 / IEC 62061 / ISO 13849|
|Integrity Target|SIL 1–3 or PL a–e|
|Demand Mode (SIL path only)|Low / High / Continuous|
|Revision|Entry revision identifier|

---

### 5.2.2 Hazard Source

|Field|Required Content|
|---|---|
|Originating HA Rows|`HA-XXX-NNN-R##` identifiers|
|Hazardous Scenario Summary|Concise description of consequence being mitigated|
|Required Risk Reduction Basis|Integrity target reference from HA|

This section establishes upstream authority and risk basis.

---

### 5.2.3 Protective Function Description

This section defines what the Safety Function must do.

It shall include:

- Triggering condition (process, state, or event)
    
- Required protective action
    
- Defined safe state
    
- Response time requirement
    
- Reset philosophy
    
- Bypass philosophy (if permitted)
    
- Voting or category intent (requirement-level, not device-level)
    

The description shall be:

- Explicit
    
- Testable
    
- Implementation-independent
    

This section is the safety analogue to the “Process Function Description” in the FRS.

---

### 5.2.4 Functional Safety Performance Requirements

This section defines quantitative performance requirements associated with the protective action.

Examples:

- Trip setpoints
    
- Allowable tolerance
    
- Maximum reaction time
    
- Required shutdown sequencing behavior
    
- De-energize-to-trip requirement (if applicable)
    

Performance criteria shall be stated quantitatively wherever possible.

---

### 5.2.5 Integrity Verification Basis

This section defines the integrity calculation framework.

Required fields:

|Field|Required Content|
|---|---|
|Verification Metric|PFDavg / PFH / PFHd|
|Calculation Methodology Reference|Section 6A (SIL) or 6B (PL)|
|Architectural Intent|Voting (1oo2, 2oo3) or Category (B–4)|
|HFT / Category Validation|As applicable|
|CCF Assumption|Beta or ISO 13849 CCF scoring basis|
|Mission Time (PL path)|Declared value|
|MTTR (if used)|Declared value|
|Proof Test Interval (SIL, low-demand)|Declared Tᵢ|

This section defines the assumptions and parameters that integrity calculations rely upon.

Assumptions declared here are controlled elements of the SRS.

---

### 5.2.6 Interfaces

This section defines safety-relevant interfaces.

|Field|Required Content|
|---|---|
|Inputs|Sensors, signals, initiating interfaces|
|Outputs|Final elements, commanded states|
|External Dependencies|Inter-system safety boundaries (if applicable)|

Interfaces shall align with ICDs and drawing allocation during PD/DD.

---

### 5.2.7 Implementation Allocation

This section establishes downstream traceability.

|Field|Required Content|
|---|---|
|Implementing Drawings|Sheet numbers (DD maturity)|
|Software Modules|Safety logic module references|
|Related FR Entries|If protective action interacts with defined process function|

This mirrors the “Implementing Artifacts” field in the FRS.

---

## 5.2.8 Verification Method

This section defines how compliance with the Safety Function requirements will be verified.

Verification methods shall include, as applicable:

1. **Integrity Verification (Analysis)**  
    Integrity calculations performed using the pathway defined in Section 6 (SIL or PL), demonstrating that the Safety Function can achieve its assigned integrity target using the credited assumptions declared in this entry.
    
2. **Functional Safety Validation (Test)**  
    FAT and SAT test steps demonstrating that the Safety Function:
    
    - Detects the defined triggering condition
        
    - Executes the required protective action
        
    - Achieves the defined safe state
        
    - Meets response time requirements
        
    - Enforces reset and bypass philosophy as specified
        
3. **Inspection or Demonstration (Where Applicable)**  
    Verification of independence, separation, or architectural constraints required by the governing standard.
    

Verification methods shall be defined at PD maturity and finalized at DD.

---

## 5.2.9 Verification Evidence

At DD maturity, each Safety Function entry shall reference verification evidence, including:

- Final integrity calculation record reference (SIL/PL pathway)
    
- FAT record reference(s) demonstrating functional safety behavior
    
- SAT record reference(s) demonstrating installed performance
    
- Proof test procedure reference (when credited/required)
    
- Any required inspection/demonstration evidence (e.g., separation/independence checks)
    

Evidence references shall enable a reviewer to trace from requirement → method → record.

---

# . Integrity Verification Methodology

---

## 6.1 General

Integrity verification shall be performed in accordance with the governing standard declared for each Safety Function.

Each Safety Function shall:

- Declare its governing standard.
    
- Declare its integrity target.
    
- Declare its verification metric.
    
- Declare all credited assumptions.
    
- Demonstrate that the calculated performance meets or exceeds the required target.
    

No Safety Function may mix SIL and PL methodologies.

---

# 6A. SIL Path — IEC 61511 / IEC 61508 / IEC 62061

---

## 6A.1 Demand Mode and Metric Selection

Demand mode is assigned during Hazard Analysis.

|Demand Mode|Metric|
|---|---|
|Low Demand (≤ 1/year)|PFDavg|
|High Demand (>1/year)|PFH|
|Continuous|PFH|

Metric selection shall not be changed in the SRS.

---

## 6A.2 Failure Rate Definitions

For each subsystem (Sensor, Logic Solver, Final Element):

- λDU = Dangerous Undetected failure rate
    
- λDD = Dangerous Detected failure rate
    
- λSU = Safe Undetected failure rate
    
- λSD = Safe Detected failure rate
    

Only dangerous failure rates affect integrity verification.

Total dangerous rate:

λD=λDU+λDD\lambda_D = \lambda_{DU} + \lambda_{DD}λD​=λDU​+λDD​

Diagnostic coverage:

DC=λDDλDDC = \frac{\lambda_{DD}}{\lambda_D}DC=λD​λDD​​

---

## 6A.3 Low Demand Mode — PFDavg

### 6A.3.1 Single Channel Approximation

For a 1oo1 subsystem with periodic proof testing:

PFDavg≈λDU⋅TI2PFD_{avg} \approx \lambda_{DU} \cdot \frac{T_I}{2}PFDavg​≈λDU​⋅2TI​​

Where:

- TIT_ITI​ = proof test interval
    
- λDU = dangerous undetected rate
    

If repair time (MTTR) is credited:

PFDavg≈λDU⋅TI2+λDD⋅MTTRPFD_{avg} \approx \lambda_{DU} \cdot \frac{T_I}{2} + \lambda_{DD} \cdot MTTRPFDavg​≈λDU​⋅2TI​​+λDD​⋅MTTR

---

### 6A.3.2 Multi-Subsystem SIF

For a typical SIF:

PFDSIF=PFDSensor+PFDLogic+PFDFinalPFD_{SIF} = PFD_{Sensor} + PFD_{Logic} + PFD_{Final}PFDSIF​=PFDSensor​+PFDLogic​+PFDFinal​

Assuming independence between subsystems.

---

### 6A.3.3 Redundant Architectures (Example 1oo2)

For 1oo2 architecture with beta model:

PFD1oo2≈β⋅λDU⋅TI2+(1−β)2⋅(λDU⋅TI2)2PFD_{1oo2} \approx \beta \cdot \lambda_{DU} \cdot \frac{T_I}{2} + (1 - \beta)^2 \cdot \left( \lambda_{DU} \cdot \frac{T_I}{2} \right)^2PFD1oo2​≈β⋅λDU​⋅2TI​​+(1−β)2⋅(λDU​⋅2TI​​)2

Where:

- β = common cause factor
    
- Independent channel assumption required
    

More detailed IEC equations may be used for exact modeling.

---

## 6A.4 High Demand / Continuous Mode — PFH

For high-demand systems:

PFH=λDPFH = \lambda_DPFH=λD​

For redundant systems, apply series/parallel reliability math including β.

---

## 6A.5 Hardware Fault Tolerance (HFT)

Architecture must satisfy IEC hardware constraints.

For SIL verification:

|SIL|Minimum HFT (Type A/B dependent)|
|---|---|
|SIL 1|HFT ≥ 0|
|SIL 2|HFT ≥ 0 or 1 (per device type)|
|SIL 3|HFT ≥ 1|

Type A vs Type B device classification shall follow IEC 61508.

---

## 6A.6 Common Cause Failure (CCF)

Beta factor shall be:

- Declared in SRS
    
- Justified by design measures (separation, diversity, independence)
    

Typical conservative values:

- β = 5–10% (unless justified otherwise)
    

CCF must be included in redundant calculations.

---

## 6A.7 SIL Ranges

### Low Demand (PFDavg)

|SIL|Range|
|---|---|
|SIL 1|≥10⁻² to <10⁻¹|
|SIL 2|≥10⁻³ to <10⁻²|
|SIL 3|≥10⁻⁴ to <10⁻³|

### High Demand / Continuous (PFH)

|SIL|Range|
|---|---|
|SIL 1|≥10⁻⁶ to <10⁻⁵|
|SIL 2|≥10⁻⁷ to <10⁻⁶|
|SIL 3|≥10⁻⁸ to <10⁻⁷|

---

## 6A.8 Proof Testing

Proof testing applies only to low-demand SIL functions.

Requirements:

- Tᵢ declared in SRS
    
- Coverage consistent with λDU assumptions
    
- Interval aligned with maintenance governance
    

Proof test interval directly affects PFDavg.

Changing Tᵢ requires SRS revision.

---

## 6A.9 Systematic Capability

Systematic capability (SC) shall meet or exceed required SIL.

For certified devices:

- Device SIL capability shall be documented.
    

For non-certified devices:

- Route 2H or prior-use justification shall be documented.
    

## 6A.10 Example A — SIL Path (IEC 61511/61508): Low-demand PFDavg for a SIF

**Goal:** Verify a **low-demand** SIF meets **SIL 2** (PFDavg between 10−310^{-3}10−3 and 10−210^{-2}10−2).

### A.1 Assumptions (declared in the SRS entry)

- Demand mode: **Low demand**
    
- Proof test interval: TI=1T_I = 1TI​=1 year =8760= 8760=8760 hr
    
- Repair time: MTTR=8MTTR = 8MTTR=8 hr
    
- Common cause factor for redundant sensors: β=0.05\beta = 0.05β=0.05
    

### A.2 Architecture

- **Sensors:** 1oo2 (two transmitters, either can trip)
    
- **Logic solver:** 1oo1
    
- **Final element:** 1oo1 (single valve/relay)
    

### A.3 Failure-rate inputs (per channel)

|Subsystem|Architecture|λDU\lambda_{DU}λDU​ (/hr)|λDD\lambda_{DD}λDD​ (/hr)|
|---|---|---|---|
|Sensor (each)|1oo2|2.0×10−72.0\times10^{-7}2.0×10−7|1.0×10−71.0\times10^{-7}1.0×10−7|
|Logic|1oo1|1.0×10−71.0\times10^{-7}1.0×10−7|5.0×10−75.0\times10^{-7}5.0×10−7|
|Final|1oo1|3.0×10−73.0\times10^{-7}3.0×10−7|1.0×10−71.0\times10^{-7}1.0×10−7|

### A.4 Equations used

**1oo1 (low demand):**

PFDavg=λDUTI2+λDDMTTRPFD_{avg} = \lambda_{DU}\frac{T_I}{2} + \lambda_{DD}MTTRPFDavg​=λDU​2TI​​+λDD​MTTR

**1oo2 sensors (simplified, low demand, includes β\betaβ):**

PFDavg,1oo2≈(1−β)2⋅λDU2TI23  +  β⋅λDUTI2PFD_{avg,1oo2} \approx (1-\beta)^2\cdot\frac{\lambda_{DU}^2 T_I^2}{3} \;+\; \beta\cdot\lambda_{DU}\frac{T_I}{2}PFDavg,1oo2​≈(1−β)2⋅3λDU2​TI2​​+β⋅λDU​2TI​​

> This is the “cheat-sheet” form that captures the two big effects: independent DU overlap term + CCF term. If you later want the fully expanded IEC form (with DD cross-terms), you can add it, but this version is practical and conservative in most design work.

### A.5 Calculations

#### A.5.1 Sensors (1oo2)

Compute:

PFDind=(1−0.05)2⋅(2.0×10−7)2⋅(8760)23PFD_{ind}=(1-0.05)^2\cdot\frac{(2.0\times10^{-7})^2\cdot(8760)^2}{3}PFDind​=(1−0.05)2⋅3(2.0×10−7)2⋅(8760)2​ PFDCCF=0.05⋅(2.0×10−7)⋅87602PFD_{CCF}=0.05\cdot(2.0\times10^{-7})\cdot\frac{8760}{2}PFDCCF​=0.05⋅(2.0×10−7)⋅28760​

Result:

- PFDsensor≈4.47×10−5PFD_{sensor}\approx 4.47\times10^{-5}PFDsensor​≈4.47×10−5
    

#### A.5.2 Logic solver (1oo1)

PFDlogic=1.0×10−7⋅87602+5.0×10−7⋅8PFD_{logic}=1.0\times10^{-7}\cdot\frac{8760}{2}+5.0\times10^{-7}\cdot 8PFDlogic​=1.0×10−7⋅28760​+5.0×10−7⋅8

- PFDlogic≈4.42×10−4PFD_{logic}\approx 4.42\times10^{-4}PFDlogic​≈4.42×10−4
    

#### A.5.3 Final element (1oo1)

PFDfinal=3.0×10−7⋅87602+1.0×10−7⋅8PFD_{final}=3.0\times10^{-7}\cdot\frac{8760}{2}+1.0\times10^{-7}\cdot 8PFDfinal​=3.0×10−7⋅28760​+1.0×10−7⋅8

- PFDfinal≈1.315×10−3PFD_{final}\approx 1.315\times10^{-3}PFDfinal​≈1.315×10−3
    

#### A.5.4 Total SIF PFDavg

PFDSIF=PFDsensor+PFDlogic+PFDfinalPFD_{SIF}=PFD_{sensor}+PFD_{logic}+PFD_{final}PFDSIF​=PFDsensor​+PFDlogic​+PFDfinal​

- PFDSIF≈1.80×10−3PFD_{SIF}\approx 1.80\times10^{-3}PFDSIF​≈1.80×10−3
    

### A.6 Result

- 1.80×10−31.80\times10^{-3}1.80×10−3 is **within SIL 2** (≥ 10−310^{-3}10−3 to < 10−210^{-2}10−2) → **PASS for SIL 2**
    
- Not within SIL 3 (would need < 10−310^{-3}10−3) → **FAIL for SIL 3**
    

### A.7 Design insight (optional note under the example)

This example shows a common reality: **the final element dominates** PFDavg. To reach SIL 3 you’d typically need one or more of:

- reduced TIT_ITI​,
    
- redundancy (e.g., 1oo2 final elements),
    
- better diagnostics / lower λDU\lambda_{DU}λDU​,
    
- improved CCF controls (where redundancy exists).
    

---

---

# 6B. PL Path — ISO 13849

---

## 6B.1 PL Determination Workflow

1. Determine required PLr (from HA).
    
2. Select architecture Category (B–4).
    
3. Determine MTTFd per channel.
    
4. Determine DCavg.
    
5. Evaluate CCF score (≥ 65 points required).
    
6. Calculate PFHd.
    
7. Confirm achieved PL ≥ PLr.
    

---

## 6B.2 MTTFd Categories

|Category|MTTFd Range|
|---|---|
|Low|3 to <10 years|
|Medium|10 to <30 years|
|High|30 to 100 years|

MTTFd per channel calculated:
 Implementing drawing sheet numbers
MTTFd=1λDMTTF_d = \frac{1}{\lambda_D}MTTFd​=λD​1​

---

## 6B.3 Diagnostic Coverage (DCavg)

|Level|DCavg|
|---|---|
|Low|< 60%|
|Medium|60–90%|
|High|> 90%|

DCavg must match architectural category limits.

---

## 6B.4 PFHd Calculation

PFHd=∑λD (adjusted for category and DC)PFH_d = \sum \lambda_D \text{ (adjusted for category and DC)}PFHd​=∑λD​ (adjusted for category and DC)

Result must fall within PL band:

|PL|PFHd|
|---|---|
|PLa|≥10⁻⁵ to <10⁻⁴|
|PLb|≥3×10⁻⁶ to <10⁻⁵|
|PLc|≥10⁻⁶ to <3×10⁻⁶|
|PLd|≥10⁻⁷ to <10⁻⁶|
|PLe|≥10⁻⁸ to <10⁻⁷|

---

## 6B.5 CCF (PL Path)

ISO 13849 requires ≥65 points using Annex F checklist.

CCF evaluation must be documented.

---

## 6B.6 Example B — PL Path (ISO 13849): Achieved PL verification

**Goal:** Verify a guard interlock safety function meets **PLr = PLd**.

### B.1 Inputs (declared in the SRS entry)

- Required PLr: **PLd**
    
- Architecture: **Category 3** (dual channel, single fault does not lead to loss of safety function)
    
- Per-channel MTTFd: **High** (e.g., 50 years)
    
- DCavg: **Medium** (e.g., 95%)
    
- CCF score (Annex F): **≥ 65** → Category claim valid
    
- Mission time: declared (commonly 20 years unless otherwise specified)
    

### B.2 Achieved PL (table-based determination)

Using ISO 13849-1 mapping:

- Category 3 + MTTFd High + DCavg Medium → **PLd**
    

### B.3 Result

- Achieved PL = **PLd**
    
- Required PLr = **PLd**
    
- Achieved ≥ Required → **PASS**
    

### B.4 PFHd band check (informative)

PLd corresponds to:

10−7≤PFHd<10−610^{-7} \le PFH_d < 10^{-6}10−7≤PFHd​<10−6

If you compute PFHd numerically (optional in your standard), the computed PFHd must fall in that band (or better).

## 6C Assumption Governance

Each SRS entry shall explicitly declare:

- Failure rate sources
    
- DC assumptions
    
- β (SIL path)
    
- Tᵢ (SIL low demand)
    
- MTTR (if credited)
    
- Mission time (PL path)
    
- Architecture (HFT or Category)
    

Integrity calculations shall use only declared assumptions.

Changes to assumptions require SRS revision and downstream review.

---
# 7. Traceability

---

## 7.1 Principle

Each Safety Function defined in the SRS shall be fully traceable:

- Upstream to Hazard Analysis
    
- Lateral to Functional Requirements (where applicable)
    
- Downstream to architecture, implementation, and validation artifacts
    

Traceability is enforced through structured identifiers and the Requirements Traceability Matrix (RTM).

No Safety Function shall exist without upstream origin or downstream allocation.

---

## 7.2 Upstream Traceability

Each SRS entry shall reference:

- One or more originating Hazard Analysis identifiers (`HA-XXX-NNN-R##`)
    
- The assigned integrity target from Hazard Analysis
    
- The declared governing standard
    
- The demand mode (SIL path only)
    

The SRS shall not alter the integrity target assigned in Hazard Analysis.  
If risk reassessment changes the target, formal revision of both HA and SRS is required.

---

## 7.3 Lateral Traceability — Functional Requirements

Where a Safety Function interacts with defined process behavior, the SRS entry shall reference relevant Functional Requirement identifiers (`FR-XXX-NNN`).

Examples:

- A safety trip that overrides a process control function
    
- A permissive tied to an operational mode
    
- A reset condition dependent on defined process states
    

This linkage ensures:

- Functional and safety requirements remain coherent
    
- Process logic and safety logic do not diverge
    

---

## 7.4 Downstream Allocation

Each SRS entry shall be allocated to implementation artifacts during PD/DD.

At Detailed Design maturity, each Safety Function shall reference:
   
- Device tags (if applicable)
    
- Software module identifiers
    
- ICD references where safety crosses system boundaries
    

Allocation may be recorded within the SRS entry and shall be enforced in the RTM.

No implementation artifact may claim safety function authority without a governing `SF-XXX-NNN`.

---

## 7.5 Verification Traceability

Each Safety Function shall be traceable to:

- Integrity calculation record (Section 6 reference)
    
- FAT procedure reference(s)
    
- SAT procedure reference(s)
    
- Proof test procedure (if credited)
    

The RTM shall demonstrate bidirectional traceability:

HA → SRS → Drawings / Software → FAT/SAT → Records

---

## 7.6 Identifier Integrity

The following rules apply:

- `SF-XXX-NNN` identifiers are immutable once issued.
    
- Retired Safety Functions shall not be renumbered or reused.
    
- Hazard Analysis and SRS identifiers must match exactly.
    
- System abbreviation codes shall remain consistent across:
    
    - HA
        
    - FRS
        
    - SRS
        
    - FMEA
        
    - Drawings
        
    - RTM
        

Identifier drift is prohibited.

---

## 7.7 Change Management

Changes to any of the following require formal revision of the SRS entry:

- Integrity target
    
- Governing standard
    
- Demand mode
    
- Proof test interval
    
- Mission time
    
- CCF assumptions
    
- Architecture intent affecting integrity
    
- Failure rate sources
    

Revision of the SRS entry shall trigger review of:

- Integrity calculations
    
- FAT/SAT procedures
    
- Proof test procedures
    
- RTM entries

---

# 8. Worked Example — Complete Safety Function Entry

---

## 8.1 Header

|Field|Value|
|---|---|
|SF ID|SF-PRES-001|
|System|High-Pressure Reactor|
|Governing Standard|IEC 61511|
|Integrity Target|SIL 2|
|Demand Mode|Low Demand|
|Verification Metric|PFDavg|
|Revision|Rev A|

---

## 8.2 Hazard Source

|Field|Value|
|---|---|
|Originating HA Rows|HA-PRES-003-R02|
|Hazardous Scenario|Reactor overpressure leading to vessel rupture and personnel injury|
|Required Risk Reduction|SIL 2 assigned via LOPA|

The integrity target and demand mode are derived directly from Hazard Analysis.

---

## 8.3 Protective Function Description

The Safety Function shall:

- Detect reactor pressure ≥ 250 psig.
    
- Initiate reactor isolation and feed shutdown.
    
- De-energize feed control valve FV-101.
    
- Close isolation valve XV-201.
    
- Place reactor into defined safe state: depressurization via relief header.
    
- Achieve protective action within 2 seconds of threshold exceedance.
    
- Require manual reset after trip.
    
- Prevent reset while pressure remains ≥ 240 psig.
    
- Disallow bypass except under controlled maintenance mode.
    

Voting Intent:

- Pressure detection: 1oo2 transmitters.
    
- Final element: single isolation valve.
    

This description is implementation-independent and testable.

---

## 8.4 Functional Safety Performance Requirements

- Trip setpoint: 250 psig ± 2 psig
    
- Maximum response time: 2 seconds
    
- Reset permissive: Pressure < 240 psig
    
- De-energize-to-trip architecture required
    
- Valve fail position: Closed on loss of power
    

---

## 8.5 Integrity Verification Basis

### Architectural Intent

- Sensors: 1oo2
    
- Logic Solver: 1oo1 safety PLC
    
- Final Element: 1oo1 shutdown valve
    
- HFT: 1 at sensor level
    
- β (CCF): 0.05
    
- Proof Test Interval (Tᵢ): 1 year
    
- MTTR: 8 hours
    

### Failure Rate Sources

- Transmitter λDU = 2.0×10⁻⁷ /hr
    
- Logic solver λDU = 1.0×10⁻⁷ /hr
    
- Valve λDU = 3.0×10⁻⁷ /hr
    

### Calculation Reference

Performed in accordance with Section 6A (SIL Path — Low Demand).

Result:

PFDSIF=1.8×10−3PFD_{SIF} = 1.8 \times 10^{-3}PFDSIF​=1.8×10−3

SIL 2 Range:

10−3≤PFDavg<10−210^{-3} \le PFD_{avg} < 10^{-2}10−3≤PFDavg​<10−2

Conclusion: Integrity target achieved.

---

## 8.6 Interfaces

Inputs:

- PT-101A
    
- PT-101B
    

Outputs:

- FV-101 (de-energize)
    
- XV-201 (close command)
    

External Dependencies:

- Relief header available for depressurization
    
- Control system reset interlock logic
    

---

## 8.7 Verification Method

Integrity Verification:

- PFDavg calculation per Section 6A
    
- Calculation record: CALC-SF-PRES-001-RevA
    

Functional Safety Validation:

- FAT-SF-PRES-001
    
- SAT-SF-PRES-001
    

Validation shall confirm:

- Trip at 250 psig
    
- Response time ≤ 2 seconds
    
- Safe state achieved
    
- No reset while pressure ≥ 240 psig
    
- Manual reset required
    

---

## 8.8 Verification Evidence (DD Maturity)

|Artifact|Reference|
|---|---|
|Integrity Calculation Record|CALC-SF-PRES-001-RevA|
|FAT Record|FAT-REC-SF-PRES-001|
|SAT Record|SAT-REC-SF-PRES-001|
|Proof Test Procedure|PT-SF-PRES-001|

---
# 9. Lifecycle and Review

---

## 9.1 When the SRS Is Created

The SRS document is initiated after the risk assessment study identifies Safety Functions and assigns integrity targets.

Creation sequence:

1. HAZOP study completes → hazard entries documented.
    
2. Risk assessment completes:
    
    - SIL path: LOPA → `SF-XXX-NNN` identifiers assigned; SIL targets set.
        
    - PL path: ISO 13849 risk graph → `SF-XXX-NNN` identifiers assigned; PLr determined.
        
3. **SRS entry created** → protective requirements defined; governing standard declared; integrity target recorded; verification pathway defined.
    
4. Preliminary Design phase → architectural intent selected; integrity calculations performed (Section 6A for SIL path; Section 6B for PL path); assumptions declared.
    
5. Electrical drawings and software developed → implement both FRS and SRS requirements.
    
6. FMEA performed → evaluates failure behavior of the implemented architecture and drives design iteration until SRS requirements and assumptions are satisfied.
    

The SRS shall be approved at CD maturity before Preliminary Design progresses and shall be finalized before Detailed Design is released for construction.

---

## 9.2 Management of Change Triggers

The SRS shall be reviewed and revised when any of the following occur:

|Trigger|Action Required|
|---|---|
|Process setpoint change|Review protective requirement; revise SRS entry if functional criteria change|
|Architecture change (additional channels, voting logic change)|Revise architectural intent; recalculate integrity; confirm target still achieved|
|Proof test interval change|Revise Tᵢ; recalculate PFDavg; confirm SIL target remains satisfied|
|Failure rate data update|Recalculate integrity; revise SRS if result changes|
|Device replacement with different type|Review integrity assumptions; confirm target achieved|
|Periodic revalidation (≤5 years per IEC 61511)|Review all SRS entries; confirm integrity calculations remain valid|
|Risk reassessment / LOPA revalidation|Review integrity targets; revise SRS if targets change|

---

## 9.3 Revision Control

The SRS uses letter revision designations (Rev A, Rev B, etc.).

Each revision shall document:

|Field|Content|
|---|---|
|Rev|Letter designation|
|Date|Issue date|
|Description|Summary of changes (identify affected SF entries)|
|Prepared By|Author name and role|
|Approved By|Approving authority name and role|

Changes affecting integrity targets or credited assumptions shall trigger review of:

- Integrity calculations
    
- FAT/SAT validation procedures
    
- Proof test procedures
    
- RTM entries

---

# 10. Compliance Statement

A project SRS is considered compliant with this standard when:

- All Safety Functions identified in Hazard Analysis are present.
    
- Each entry conforms to the structure defined in Section 5.
    
- Integrity verification has been performed in accordance with Section 6.
    
- Traceability is maintained per Section 7.
    
- Lifecycle maturity requirements in Section 9 are satisfied.
    

Project-specific execution checklists, role coordination procedures, and document distribution practices are governed by the Safety Documentation Standard and project safety plan.