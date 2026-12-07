# Hi, I'm Kristiyan

Software Engineering student at the Technical University of Sofia, currently also in the Alpha Python program at Telerik Academy.
## Featured projects

### [Washy](https://github.com/Kriskata1705/Washy)
*Personal project, in progress*

Washy tells drivers in Bulgaria the best day and hour to wash their car, so it stays clean as long as possible. It reads the 7-day weather forecast and gives each day a **Wash Score from 0 to 100**.

- **Scoring algorithm:** weighs rain risk over the next 5 days, expected rainfall, wet roads, wind and frost. Each day also gets a best hour, a confidence level and the reasons behind its score.
- **Forecast caching:** Bulgaria is split into grid cells of about 11 x 8 km. Everyone in the same cell shares one forecast stored in PostgreSQL, which keeps calls to the weather API low.
- **Background refresh:** a scheduled job updates the forecasts for recently requested areas.
- **Fault tolerance:** if the weather service is down, the API serves the last saved forecast.
- **Testing:** the scoring algorithm is covered by unit tests.

The API is used by a mobile client that I'm also building.

`Python` `FastAPI` `PostgreSQL` `SQLAlchemy` `Alembic` `APScheduler` `Docker` `pytest`

### [Hot Takes](https://github.com/plamen-kondev/forum_system_telerik_alpha_a78_python_team2)
*Telerik Academy final project, team of 3, in progress*

A forum for unpopular opinions about food, cars, travel, gaming and music. Users post their takes, argue in the replies and vote on the arguments. It has both a REST API and a server-rendered web interface, built in layers: routers, services and repositories.

**My part:**
- Set up the project structure and designed the database schema and demo data
- Built registration and login with bcrypt password hashing, JWT for the API and HttpOnly cookies for the browser
- Built user management and the admin panel: user search, blocking and roles
- Built the base layout, home page with live statistics, profile page and dark mode
- Wrote unit tests and reviewed teammates' pull requests

`Python` `FastAPI` `MariaDB` `Jinja2` `Bootstrap` `JWT` `pytest`

## Other projects

- **[Document Version Management System](https://github.com/IvanTsekov12/Proekt-SAP):** built in a team of five during a 3-month internship program at SAP. I was responsible for the unit tests. `Java` `Spring Boot` `MySQL` `Docker` `JUnit` `Mockito`
- **[DSA Visualizer](https://github.com/Kriskata1705/DSA-visualizer), in progress:** a web app that visualizes data structures and algorithms. `Python` `Flask` `JavaScript`

## Tech

- **Languages:** Python, Java, SQL, C (basics), JavaScript (basics)
- **Backend:** FastAPI, Flask(basics), Spring Boot, SQLAlchemy
- **Databases:** PostgreSQL, MySQL, MariaDB
- **Frontend:** HTML, CSS, Bootstrap, Jinja2
- **Testing and tools:** pytest, JUnit, Mockito, Docker, Git
- **Currently learning:** C++, Swift

## Contact

Sofia, Bulgaria | [krisiiliev05@gmail.com](mailto:krisiiliev05@gmail.com)
