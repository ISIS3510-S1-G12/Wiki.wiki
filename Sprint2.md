<h1 align="center"> Sprint 2 </h1>


<h2 align="center">Microsprints deliverables:</h2>

<p align="center">
  <a href="MS6"><img src="https://img.shields.io/badge/MS6%20-82d8d2?style=for-the-badge&logoColor=white" alt="MS6"></a>
  <a href="MS7"><img src="https://img.shields.io/badge/MS7%20-8288d8?style=for-the-badge&logoColor=white" alt="MS7"></a>
</p>

# Business Questions

## Swift

# BQ 1:

**Type:**

**Rationale:**

**Implementation:**

# BQ 2:

**Type:**

**Rationale:**

**Implementation:**

# BQ 3:

**Type:**

**Rationale:**

**Implementation:**


## Flutter


# BQ 4:

**Type:**

**Rationale:**

**Implementation:**


# BQ 5:

**Type:**

**Rationale:**

**Implementation:**


# BQ 6:

**Type:**

**Rationale:**

**Implementation:**




# Analytics pipeline


# Architectural Design

## Database

### Entity Relationship Diagram

<img width="820" height="510" alt="diagramas e r - moviles sin post it (1)" src="https://github.com/user-attachments/assets/d708ccbd-e61f-472b-a8d5-0da49a9125bd" />

The ER diagram provides a concise, academic view of SUMAQ’s information structure. It identifies the core entities: Users, Restaurants, Dishes, Offers, Reviews, Visits, and Chatbot Interactions—together with their key **attributes** and the **relationships** among them (e.g., one Restaurant **has** many Dishes and Offers; one User **writes** many Reviews and **records** many Visits). The **cardinalities** clarify permissible multiplicities (one-to-many, many-to-one) and thus reveal business rules: reviews are attributable to a single restaurant and user; visits are time-stamped, user-restaurant events; offers are issued by restaurants within validity windows. Reading the diagram, we can infer how information flows through typical scenarios (discover → visit → review) and where integrity constraints matter (no review without a user and a restaurant, no dish without a restaurant). We chose to build this diagram because it serves as a shared **conceptual schema**: it standardizes vocabulary, exposes gaps or redundancies early (e.g., difference between Visits and Reviews), and anchors later decisions on naming, consistency, and data quality. This makes the team’s reasoning about data **transparent and testable**, reduces ambiguity across stakeholders, and provides a stable reference when the system evolves—hence, it is essential for rigorous design and clear understanding of the app’s information landscape.


### Firestore Database

<img width="700" height="200" alt="Captura de pantalla 2025-10-02 144550" src="https://github.com/user-attachments/assets/1fa112c3-cc9c-4a8b-a040-717855ab39f0" />

## Architecture

## Components Diagram



<img width="800" height="450" alt="Diagrama de componentes - Página 1 (6)" src="https://github.com/user-attachments/assets/b7aa8749-cb59-4a6f-b2cd-d1e5475a58ac" />




# Implemented features