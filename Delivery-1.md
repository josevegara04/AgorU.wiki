# Delivery 1 - AgorU
**Members:**
* Alejandro Flórez Cadavid
* Alejandro García Cortés
* Samuel López Gómez
* Miguel Ángel Montoya Areiza
* José Benjamin Vega Ramírez


## 1. Introduction

## 2. References
   * Express.js documentation 
   * React documentation

## 3. Specific Requirements

   ### 3.1 Functions
   * User Registration & Authentication: Students can register using their institutional email and log in securely.
   * Course Search: Ability to search subjects by name, semester, or professor.
   * Review Posting: Students can post reviews and rate subjects; the system filters offensive language automatically.
   * Commenting System: Users can comment on shared materials with automatic moderation for inappropriate content.
   * Categorization: Courses organized by program, semester, and professor for easier navigation.
   * Resource Sharing: Upload and download study materials linked to specific courses.

 ### 3.2 Usability Requirements
   * Simple and intuitive interface, optimized for students with basic to intermediate tech skills.
   * Mobile-friendly design to ensure accessibility from smartphones and tablets.
   * Consistent layout and navigation to minimize learning curve.
   * Clear error messages and visual feedback for user actions (such as: successful review submission).

### 3.3 Logical Database Requirements
   * Database must store:
   * User profiles (name, institutional email, hashed password).
   * Course information (name, code, semester, professor).
   * Reviews (text, rating, date, linked course, user).
   * Comments on materials (linked to both user and resource).
   * Study materials metadata (file name, type, upload date, linked course).
   * All offensive content flagged by moderation must be stored in a separate log for admin review.

### 3.4 Constraints
   * Internet Connection Required: Platform is not available offline.
   * Institutional Email Restriction: Only users with an @eafit.edu.co email can post reviews or comments.
   * Content Moderation: Offensive or inappropriate content will be automatically blocked and not displayed.
   * Data Scope: Search and reviews limited to courses registered in the internal database.
   * Storage Limit: Uploaded study materials must not exceed xMB per file.