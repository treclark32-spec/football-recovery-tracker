
# Football Recovery and Film Tracker

## 1. Project Overview

Football Recovery and Film Tracker is a web application designed to help football players keep track of their daily recovery and football film study in one place.

The goal of this project is to make it easier for players to check how their bodies feel, record recovery activities, and save notes while reviewing game film.

This project was developed as a Computer Science course project.

## 2. Project Goals

The main goals of this project are to:

- Help football players monitor daily readiness.
- Track soreness levels.
- Record recovery activities.
- Keep football film study notes organized.
- Provide a simple dashboard to view saved information.

## 3. Main Features

The current MVP includes:

- **Player Dashboard:** Displays the player's recovery information.
- **Daily Readiness Check-In:** Allows players to rate how ready they feel from 1–10.
- **Soreness Tracking:** Allows players to record their soreness level from 1–10.
- **Recovery Activity Tracking:** Allows players to enter recovery activities and track the number recorded.
- **Film Review Notes:** Allows players to write and save notes about football film.
- **Browser Storage:** Uses localStorage to save information in the browser.

## 4. Technology Stack

The project uses:

- HTML – Builds the website structure.
- CSS – Controls the website's appearance and layout.
- JavaScript – Handles the application features and user interactions.
- Browser localStorage – Saves recovery information and film notes.
- Docker – Packages the application for local use.
- Nginx – Serves the website through the Docker container.
- Git and GitHub – Used for version control and project storage.
- Render – Hosts the live website.

## 5. Project Structure

```text
football-recovery-tracker/
│
├── index.html
├── style.css
├── Dockerfile
├── README.md
├── .gitignore
│
└── src/
    └── app.js
```

## 6. Live Website

The application is deployed using Render.

**Live Website:**  
https://football-recovery-tracker.onrender.com

**GitHub Repository:**  
https://github.com/treclark32-spec/football-recovery-tracker

The live website contains the current MVP features.

## 7. Local and Live Application Features

The same MVP features are available when running the application locally and when using the live Render website.

These features include:

- Daily readiness check-ins.
- Soreness tracking.
- Recovery activity tracking.
- Film review notes.
- Player dashboard.

The application uses browser localStorage. Saved information stays in the browser and website origin where it was entered. Information does not automatically sync between different browsers, devices, or the local version and the live website.

There are currently no additional application features that are available locally but missing from the live website.

## 8. How to Run the Application Locally

1. Clone the GitHub repository:

```bash
git clone https://github.com/treclark32-spec/football-recovery-tracker.git
```

2. Open the project folder:

```bash
cd football-recovery-tracker
```

3. Open `index.html` in a web browser.

You can also open the project in Visual Studio Code:

```bash
code .
```

## 9. How to Run the Application with Docker

Make sure Docker Desktop is installed and running.

### Build the Docker Image

```bash
docker build -t football-recovery-tracker .
```

### Run the Docker Container

```bash
docker run -d -p 8080:80 --name football-recovery-tracker-container football-recovery-tracker
```

### Open the Application

Visit:

http://localhost:8080

### Stop the Container

```bash
docker stop football-recovery-tracker-container
```

### Remove the Container

```bash
docker rm football-recovery-tracker-container
```

## 10. GitHub Branches and Version Control

Git and GitHub were used to manage the project and track development.

The repository includes these branches:

- `main` – Contains the final project.
- `feature/recovery-dashboard` – Contains the recovery dashboard and film tracker MVP work.
- `feature/docker-support` – Contains Docker support.
- `feature/update-readme` – Contains project documentation updates.

Feature branches were used to organize development before merging changes into the main branch.

## 11. Project Management

Jira was used to organize project tasks and track development progress.

**Jira Scrum Backlog:**  
https://treclark32.atlassian.net/jira/software/projects/FRFTSP/boards/2/backlog

Confluence was used for project documentation.

**Confluence:**  
https://treclark32.atlassian.net/wiki/x/AYAE

## 12. Testing

The application was tested locally in a web browser and through Docker.

The live Render website was also opened and tested.

Testing included:

- Opening the application.
- Checking that the dashboard displays correctly.
- Entering readiness and soreness values.
- Recording recovery activities.
- Saving football film notes.
- Checking that saved information appears in the application.
- Confirming that the Docker version opens through localhost.
- Confirming that the deployed website loads.

## 13. AI Usage

ChatGPT was used as a learning and troubleshooting resource during development.

It helped with:

- Understanding coding concepts.
- Organizing project features.
- Troubleshooting errors.
- Understanding Docker commands.
- Working through Git and GitHub commands.
- Improving project documentation.

I reviewed and tested the application as I worked on the project.

## 14. Current Limitations

The current MVP has some limitations:

- Information is saved in browser localStorage instead of a shared cloud database.
- Saved information does not automatically sync between devices.
- The application does not currently have user accounts or login functionality.
- The application does not currently include AI-powered film summaries.
- The application does not currently include a separate workout logging feature.

## 15. Future Improvements

Possible future improvements include:

- Adding a workout and mobility logging feature.
- Adding AI-powered football film summaries.
- Adding general recovery suggestions.
- Adding cloud database storage.
- Adding user accounts and login functionality.
- Adding recovery history and progress tracking over time.

These are future improvements and are not currently included in the MVP.

## 16. Conclusion

Football Recovery and Film Tracker provides a simple way for football players to record daily readiness, track soreness, record recovery activities, and save football film study notes.

The project demonstrates the use of HTML, CSS, JavaScript, browser storage, Docker, Git, GitHub, and Render to build and deploy a working web application.
