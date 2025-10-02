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

### Entity Relationship (ER) Diagram

<img width="820" height="510" alt="diagramas e r - moviles sin post it (1)" src="https://github.com/user-attachments/assets/d708ccbd-e61f-472b-a8d5-0da49a9125bd" />

The ER diagram provides a concise and clear view of SUMAQ’s information structure. It identifies the core entities: Users, Restaurants, Dishes, Offers, Reviews, Visits, and Chatbot Interactions with their key attributes and the relationships among them (e.g., one Restaurant has many dishes and Offers, one user writes many Reviews). The cardinalities clarify permissible multiplicities (one-to-many, many-to-one) and thus reveal business rules: reviews are attributable to a single restaurant and user, visits are time-stamped, user-restaurant events, offers are issued by restaurants within validity windows, etc. We produced the ER diagram to serve as a shared conceptual schema for the team because it fixes a common vocabulary, clarifies the meaning and boundaries of each concept, and exposes omissions or overlaps early (e.g., distinguishing Visits from Reviews). By making constraints and associations explicit, it supports sound reasoning about data integrity and consistent extensions of the model as the app grows. In short, the ER diagram is important because it formalizes the domain in a precise, visual form that aligns stakeholders and sustains a coherent, evolvable information structure.

### Firestore Database

<img width="700" height="200" alt="Captura de pantalla 2025-10-02 144550" src="https://github.com/user-attachments/assets/1fa112c3-cc9c-4a8b-a040-717855ab39f0" />

## Architecture

## Components Diagram



<img width="800" height="450" alt="Diagrama de componentes - Página 1 (6)" src="https://github.com/user-attachments/assets/b7aa8749-cb59-4a6f-b2cd-d1e5475a58ac" />




# Implemented features