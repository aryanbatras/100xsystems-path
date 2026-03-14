# 100xSystems Path Repository

This repository contains structured learning content organized by paths and topics for comprehensive learning.

## Repository Structure

### Overview
This is a structured learning repository containing educational content organized by paths and topics for comprehensive learning.

### Root Level
- **README.md**: Basic repository description
- **index.md**: Main index with frontmatter defining available paths
- **foundations/**: Programming fundamentals
- **system-design/**: System architecture and design topics

### Main Paths (from index.md frontmatter)
1. **foundations** - Programming fundamentals
2. **system-design** - Architecture and scalability  
3. **development** - Tools and methodologies (planned)
4. **design-patterns** - OOP and architectural patterns (planned)
5. **security** - Security principles and cryptography (planned)
6. **optimization** - Performance tuning and scalability (planned)

## Detailed Structure

### Foundations Path
**Location**: `/foundations/`
**Index**: Contains frontmatter with subfolders: `["java", "python", "javascript", "data-structures"]`

#### Java Programming
**Location**: `/foundations/java/`
**Subfolders**: `["variables", "multithreading", "collections"]`

##### Variables Module
**Location**: `/foundations/java/variables/`
**Subfolders**: `["primitive-types", "reference-types", "memory-allocation", "variable-scoping"]`

- **primitive-types/index.md**: 8 primitive types with detailed examples
- **reference-types/index.md**: Object references, arrays, strings
- **memory-allocation/index.md**: Stack vs heap, garbage collection
- **variable-scoping/index.md**: Instance, static, local variables

##### Other Java Topics
- **collections/**: Collections framework
- **multithreading/**: Concurrent programming

#### Other Foundation Topics
- **python/**: Python programming (planned)
- **javascript/**: JavaScript programming (planned)  
- **data-structures/**: Fundamental data structures (planned)

### System Design Path
**Location**: `/system-design/`
**Subfolders**: `["architecture", "scalability", "distributed-systems"]`

#### Topics Covered
- System design process and concepts
- Architectural patterns (microservices, event-driven, serverless)
- Database design (SQL vs NoSQL)
- Caching strategies
- Load balancing
- Security considerations
- Monitoring and observability

## File Structure Pattern

### Index Files
Each directory contains an `index.md` file with:
- YAML frontmatter with title, description, subfolders array
- Markdown content with overview and topics
- Hierarchical organization

### Content Files
- All content is in Markdown format
- Rich with code examples (Java, Python)
- Comprehensive explanations with best practices
- Structured with clear headings and subheadings

### Frontmatter Structure
```yaml
---
title: "Topic Title"
description: "Topic description"
subfolders: ["subfolder1", "subfolder2"]
---
```

## Implementation Guide

### Parsing Strategy
1. **Start at root** - Read `/index.md` for main paths
2. **Recursive traversal** - Follow subfolders array in each index.md
3. **Content extraction** - Read all `.md` files for content
4. **Hierarchy building** - Use directory structure and frontmatter

### Key Patterns
- Every directory has an `index.md` with metadata
- Subfolders are explicitly defined in frontmatter arrays
- Content is educational with practical examples
- Consistent naming conventions (kebab-case for folders)

### Content Types
- **Tutorials**: Step-by-step learning content
- **Reference**: Comprehensive topic coverage
- **Examples**: Code snippets and practical implementations
- **Best Practices**: Guidelines and recommendations

This repository is designed as a comprehensive learning platform with structured, hierarchical content that can be easily parsed and processed programmatically.