The Person Information System, internally referred to as **Pehchan**, is the foundational layer of the Aadhya ecosystem. It is designed to capture a holistic understanding of each individual while prioritizing privacy and minimizing the collection of personally identifiable information (PII).

Rather than focusing on identification, Pehchan focuses on **representation** — capturing the attributes that shape a person's lived experience and potential. This system informs all downstream modules including content delivery, skill mapping, and job matching.

### Core Profile Dimensions

Pehchan builds a rich, multidimensional profile of each person across the following categories:

#### 1. Intelligences
Based on Howard Gardner’s theory of Multiple Intelligences, Pehchan aims to assess and categorize individuals across domains such as:
- Linguistic
- Logical-Mathematical
- Spatial
- Musical
- Bodily-Kinesthetic
- Interpersonal
- Intrapersonal
- Naturalistic

#### 2. Physical Attributes
Information about physical abilities or disabilities is gathered to tailor interfaces and content delivery. This includes:
- Sensory conditions (e.g. vision, hearing)
- Mobility or motor control characteristics

#### 3. Personality Traits
Traits such as:
- Introversion/extroversion
- Emotional responsiveness
- Social confidence
- Motivation styles

These traits are used to guide personalization in learning and interaction strategies.

#### 4. Financial Situation
General indicators of financial health and access to resources are recorded to:
- Identify systemic barriers
- Enable targeted support
*Note: Sensitive financial data is intentionally avoided.*

#### 5. People Around Them
Details about the individual’s support ecosystem:
- Parents
- Guardians
- Educators
- Peers or caregivers

This helps map social influence and available support.

#### 6. General Metadata
Contextual data such as:
- Region or place of origin
- Language(s) spoken
- Socio-cultural background
- Preferred communication modes

This ensures that all content and interactions are contextually relevant.

---

Each Pehchan profile is designed to evolve over time as new data is collected through interaction, observation, and trusted input. It is a **living, adaptive representation** of the person that powers personalization throughout the Aadhya platform.

---

# Pehchan – Implementation Details

## Overview

Pehchan is the foundational Person Information System in the Aadhya ecosystem. It is designed to capture a real-time, evolving representation of each individual using **non-PII, score-based data**. Rather than collecting fixed data points, Pehchan tracks a person's capabilities, traits, and context through structured activity engagement — forming a living profile that feeds into all other modules in the system.

The emphasis is on **representation over identification**, allowing the system to personalize learning, interactions, and opportunities based on a deep, respectful understanding of the person.

---

## Key Concepts

### 1. Score-Based Attribute Modeling

- Every individual is represented through **attribute scores** across key dimensions such as intelligences, physical attributes, personality traits, financial context, social support, and metadata.
- These scores are updated continuously and represent a dynamic understanding of the individual.
- Attributes are **hierarchical** — each major category contains multiple **nested sub-attributes**.

### 2. Activity-Driven Profile Updates

- Individuals complete a variety of activities, each linked to specific attributes it influences.
- Activity completion updates scores in real-time, providing an evolving, data-driven view of the person.
- Activity performance, engagement, and patterns of usage are also tracked to refine future recommendations.

### 3. Content Adaptation Based on Profile

- As attribute scores update, the platform dynamically adapts:
  - What types of content the individual receives
  - How content is presented (modality, format, difficulty)
  - Which activities are prioritized for reinforcement or advancement

- This allows the system to **respond to user preferences and strengths**, ensuring higher engagement and more effective learning.

---

## Roles and Access

### Person

- Interacts with the platform through accessible, tailored content
- Views their own profile insights and learning progression
- Receives recommended activities based on strengths, needs, and engagement

### Teacher

- Uses the platform like a regular person
- Additionally:
  - Can view analytics for assigned learners
  - Can assign or recommend activities
  - Sees comparative insights across students
  - Can contribute to manual content creation

### Parent

- Linked to one or more learners
- Can view their child’s profile summary and activity performance
- Gains insights into the child’s strengths, challenges, and learning style

---

## Content Ecosystem

- Activities are a mix of:
  - **Manually created** content (by teachers or admins)
  - **AI-generated** content based on profile gaps, preferences, or emerging trends

- Content is tagged to influence specific attributes, and its outcomes are used to refine the profile.

---

## Integration Across Aadhya

- **Interaction Platform**: Uses the Pehchan profile to personalize UI, content format, and accessibility settings.
- **Skill-Based Learning Platform**: Aligns learning paths and difficulty levels to the person's profile.
- **Job Marketplace**: Uses score data to evaluate skill-to-job fit and eligibility.

---

## Analytics and Feedback

- Users receive insights such as:
  - Their strongest intelligences
  - Engagement patterns and preferred content types
  - Recent activity impact on personal growth

- Teachers and parents view analytics tailored to their role:
  - Progress over time
  - Areas of concern or opportunity
  - Comparative performance across students or siblings

---

## Guiding Principles

- **Privacy-first**: Avoid PII wherever possible
- **Adaptive by design**: Profiles evolve through interaction, not forms
- **Empowering, not reductive**: Designed to reveal strengths and potential
- **Inclusive and contextual**: Always sensitive to the individual’s lived environment
