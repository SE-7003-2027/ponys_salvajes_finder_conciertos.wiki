# Welcome to the Ponys Salvajes | Concert Finder Wiki 🎸

## 📖 About the Project and Framework
Concert Finder is a software engineering project developed by the **Ponys Salvajes** team. It is a web application designed to search, discover, and track musical events.

To manage our development process, we follow the **User Story Mapping (USM)** framework. This methodology allows us to visualize the complete user journey and prioritize tasks in incremental deliveries through two-week Sprints. By mapping user stories, the team ensures continuous delivery of functional value without losing sight of the overall product vision.

## 💻 Chosen Technologies (Stack)
We selected the following technologies to ensure a modern, scalable, and efficient development:
* **Frontend (React):** Chosen for its component-based architecture, which streamlines the development of an interactive and responsive user interface.
* **Backend (Express + Node.js):** Provides a lightweight and high-performance server. Using Node.js allows us to keep JavaScript as the primary language across the entire project.
* **Database (PostgreSQL):** A robust relational database, ideal for maintaining the integrity of user data, histories, and preferences.
* **External APIs:** 
  * *Spotify Web API:* Essential for analyzing user music tastes and generating accurate recommendations based on their listening history.
  * *Ticketmaster API:* An industry-leading provider used to fetch official data, dates, venues, and direct ticket purchase links.

## 🛠️ Pull Request (PR) Guide
To maintain code quality and organization, all developers must integrate their changes using the repository's official Pull Request template.

**Steps to follow:**
1. Create your working branch from the agreed base branch (e.g., `initial-structure`).
2. Commit your changes following the *Conventional Commits* specification (e.g., `feat:`, `docs:`, `fix:`).
3. Push your branch (`git push`) and open a Pull Request on GitHub.
4. When opening the PR, the `.github/pull_request_template.md` file will automatically load in the description box.
5. **You must fill out the template:**
   * **Description:** Briefly explain what your code does.
   * **Related Issue:** Use closing keywords to close issues automatically (e.g., `Closes #15`).
   * **Type of Change:** Check the appropriate box with a lowercase `x` (i.e., `[x]`).
   * **Checklist:** Verify that your code meets all team standards.
6. Request a review from team members and wait for at least one *Approve* before merging.