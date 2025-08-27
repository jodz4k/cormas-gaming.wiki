# Serious Games Extension for Cormas  

This project extends the **Cormas platform** with generic support for **serious games**, enabling players to interact directly with the environment and autonomous agents. By introducing “playable” components into Cormas, the project demonstrates how an **agent-based modeling platform** can serve as a flexible foundation for **participatory serious games**.  

---

## Goal  

The goal of this project was to deliver a **first working prototype** of a serious game extension for Cormas. The main objectives were:  

1. **CMGame class implementation** – Design and implement a `CMGame` class extending `CMSimulation`, enabling simulations where players act directly as agents.  
2. **Smartphone-ready user interface** – Develop a lightweight browser-based UI allowing players to interact with the system in real time.  
3. **Web server with concurrency support** – Implement a web server (using **Zinc**) to enable simultaneous multiplayer interaction.  
4. **Optimization and usability** – Improve performance, conduct testing, and add visual enhancements.  
5. **Documentation and tutorials** – Provide resources so future researchers and developers can build on this work.  

---

## What I Did – Main Results and Contributions  

Over the course of the project, I:  

1. **CMGame class implementation** – Designed and implemented the `CMGame` class as a subclass of `CMSimulation`, enabling simulations where players act directly as agents.  
2. **Web server integration** – Developed `CMGameHttpServer` using the Zinc framework, creating interactive routes for real-time interaction.  
3. **Game logic and event handling** – Built supporting classes (`CMState`, `CMClickEvent`) to manage global state, player actions, and round synchronization.  
4. **User interface development** – Designed a lightweight browser-based UI optimized for smartphone access.  
5. **Testing** – Wrote tests for the provided architecture to ensure robustness and correctness.  
6. **Community engagement** – Presented the project at **ESUG**, contributed a research paper, and participated in **Cormas and Pharo** community events, including volunteering at ESUG workshops.  

---
## What I Did Not Do – Future Work
  
## What code was merged

Cormas is Open source framework that is plugin based and has plugin based architecture. My code is in the separated repository which can be loaded as plugin.
- 

---

## Documentation  

### Tutorial – How to start the project
 
