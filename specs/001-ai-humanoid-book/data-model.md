# Data Model: AI Humanoid Robotics Book

## Entity: Book Chapters

**Description**: The 11 required chapters that form the complete technical book, each containing modules, subtopics, and explanations

**Fields**:
- chapter_number: Integer (1-11)
- chapter_title: String (e.g., "Introduction to Humanoid Robotics")
- chapter_slug: String (URL-friendly version for Docusaurus)
- modules: List of Module entities
- overview: String (brief chapter description)
- prerequisites: List of String (required knowledge before reading)
- learning_objectives: List of String (what reader will learn)

**Relationships**:
- Contains multiple Module entities
- Sequential relationship with other Chapter entities (ordered 1-11)

**Validation rules**:
- chapter_number must be between 1 and 11
- chapter_title must match the required structure from specification
- modules list must not be empty
- All chapters must follow sequential order

## Entity: Module

**Description**: Subsections within each chapter that cover specific topics

**Fields**:
- module_title: String (e.g., "What Is a Humanoid Robot")
- module_slug: String (URL-friendly version)
- content_sections: List of ContentSection entities
- overview: String (brief module description)
- key_concepts: List of String (important concepts covered)

**Relationships**:
- Belongs to one Chapter entity
- Contains multiple ContentSection entities

**Validation rules**:
- module_title must be unique within the parent Chapter
- content_sections list must not be empty
- module_title must match the required structure from planning

## Entity: ContentSection

**Description**: Individual sections within modules containing specific explanations

**Fields**:
- section_title: String (e.g., "Historical Context")
- section_type: Enum (overview, explanation, example, diagram_description)
- content: String (the actual text content)
- concept_explanation: String (what the concept means)
- system_reasoning: String (system-level thinking about the concept)
- examples: List of String (practical examples)

**Relationships**:
- Belongs to one Module entity

**Validation rules**:
- section_type must be one of the defined enum values
- content must not be empty
- concept_explanation and system_reasoning must be present

## Entity: DiagramDescription

**Description**: Text-based descriptions of diagrams and architecture that would be visual in a complete book

**Fields**:
- diagram_title: String (e.g., "Sense-Think-Act Loop Architecture")
- diagram_type: Enum (system_architecture, flowchart, block_diagram, process_diagram)
- description: String (detailed text description of the visual element)
- purpose: String (why this diagram is important)
- key_components: List of String (main elements shown in the diagram)

**Relationships**:
- Referenced by multiple ContentSection entities
- May be referenced by multiple Module entities

**Validation rules**:
- diagram_type must be one of the defined enum values
- description must be detailed enough to visualize the diagram
- key_components list must not be empty

## Entity: BookMetadata

**Description**: Overall metadata for the entire book

**Fields**:
- title: String ("AI Humanoid Robotics: Intelligence, Embodiment, and System Design")
- subtitle: String ("A Complete Guide for GIAIC Students and AI Robotics Learners")
- author: String ("AI Humanoid Robotics Systems Architect")
- target_audience: List of String ("GIAIC students", "AI & robotics learners", "Hackathon judges")
- prerequisites: List of String ("Basic Python knowledge", "No prior humanoid robotics experience")
- total_chapters: Integer (11)
- publication_status: Enum (draft, in_progress, completed)
- hackathon_ready: Boolean (whether content meets judge-ready standards)

**Relationships**:
- Contains multiple Chapter entities
- Validation depends on all Chapter entities being complete

**Validation rules**:
- title must match the specified book title
- total_chapters must equal 11
- hackathon_ready is true only when all chapters are completed and meet quality standards