# Serious Games Extension for Cormas  

This project extends the **Cormas platform** with generic support for **serious games**, enabling players to interact directly with the environment and autonomous agents. By introducing “playable” components into Cormas, the project demonstrates how an **agent-based modeling platform** can serve as a flexible foundation for **participatory serious games**.  

Bigger introduction was written here: [link to introduction page](https://github.com/jodz4k/cormas-gaming/wiki/Introduction)

---

## Goal  

The goal of this project was to deliver a **first working prototype** of a serious game extension for Cormas. The main objectives were:  

1. **CMGame class implementation** – Design and implement a `CMGame` class extending `CMSimulation`, enabling simulations where players act directly as agents.  
2. **Smartphone-ready user interface** – Develop a lightweight browser-based UI allowing players to interact with the system in real time.  
3. **Web server with concurrency support** – Implement a web server (using **Zinc**) to enable simultaneous multiplayer interaction.  
4. **Optimization and usability** – Improve performance, conduct testing, and add visual enhancements.  
5. **Documentation and tutorials** – Provide resources so future researchers and developers can build on this work.
6. **Research paper** – Write and submit a research paper to present the project’s results and contributions to the broader community.

The goal of the project can best be illustrated through the following architecture:

<img width="207" height="391" alt="image" src="https://github.com/user-attachments/assets/152800e9-c542-453d-861e-ef967419b936" />


---

## What I Did – Main Results and Contributions  

Over the course of the project, I:  
1. **CMGame class implementation** – Designed and implemented the `CMGame` class as a subclass of `CMSimulation`, enabling simulations where players act directly as agents.  
2. **Web server integration** – Developed `CMGameHttpServer` using the Zinc framework, creating interactive routes for real-time interaction.  
3. **Game logic and event handling** – Built supporting classes (`CMState`, `CMClickEvent`) to manage global state, player actions, and round synchronization.  
4. **User interface development** – Designed a lightweight browser-based UI optimized for smartphone access.  
5. **Testing** – Wrote tests for the provided architecture to ensure robustness and correctness.  
6. **Community engagement** – Presented the project at **ESUG**, presented a research paper, and participated in **Cormas and Pharo** community events, including volunteering at ESUG workshops.  
7. **Research paper** - Submitted a research paper that formalizes the project’s contributions, highlighting the integration of serious games into Cormas and presenting the developed prototype to the wider academic and developer community. Paper can be read on this link: <insert link>

What was done can best be illustrated through the following architecture:
<img width="1105" height="557" alt="image" src="https://github.com/user-attachments/assets/db0297f8-affd-4691-8956-de67a6fa6bcc" />

---
## What I Did Not Do – Future Work

Over the next stages of development, the following areas remain to be addressed:
1. **Administrative and supporting tools** – Develop admin options for starting and resetting rounds, create real-time monitoring tools for tracking player progress.

2. **Documentation and tutorials** – Extend technical documentation for the web interface and game logic, prepare a comprehensive user and developer guide (Markdown/PDF), and create tutorials for running the server and customizing the interface. The tutorials are supposed to be posted on cormas official site. 

3. **Interface enhancements** – Improve the browser-based UI with better role selection, round display, and action buttons, as well as add a visible round timer for smoother player experience.

4. **Data collection and analysis** – Implement logging of player actions per round, provide export options in CSV/JSON formats, and ensure the accuracy and reliability of collected data.

## What code was merged

Cormas is Open source framework that is plugin based and has plugin based architecture. My code is in the separated repository which can be loaded as plugin which means that my code might be fully merged into the Cormas. 

---

## Documentation  

### Tutorial – How to start the project

#### Running the Server  

1. Open the Pharo image with all project classes loaded.  

2. In a Playground, run:  

```smalltalk
CMGameHttpServer new start.
```
And if you want to have a transcript of the server responses, run:

```smalltalk
Transcript open.
```
After that, open your web browser and go to:

http://localhost:9090/home

