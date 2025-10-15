# Business Plan – Sprint 2

## 6. Marketing & Sales Strategy

### Target Audience

Our primary audience includes:

* Technology-driven museums and corporate exhibition centers seeking to enhance visitor engagement.
* Educational institutions interested in interactive learning experiences.
* Innovation and robotics events that require automated guides.

According to data from the World Museum Report 2024, 68% of visitors prefer interactive experiences using digital technologies, and institutions investing in robotics have increased by 23% in the last 3 years.
These numbers support the introduction of an intelligent guide robot as a differentiating element in visitor experiences.

### Marketing Strategy

To introduce and promote the Yamaha Museum Guide Robot, we propose a multi-channel strategy:

1. Brand Awareness

   * Launch campaign under the theme: “The future of guided tours — powered by Yamaha Robotics.”
   * Presence in technology and museum innovation fairs (e.g., CES, SmartMuseum Expo).
   * Press releases and blog posts in robotics and cultural innovation media.

2. Digital Marketing

   * Website with demo videos and simulation of robot interaction.
   * LinkedIn campaigns targeting museum administrators and tech directors.
   * Social media content (Instagram, YouTube Shorts, TikTok) showcasing visitor interactions with the robot.

3. Public Relations

   * Partnership with Yamaha’s communication team to present the project in corporate innovation programs.
   * Collaborations with local universities to showcase the project as an R&D success story.

### Sales Strategy

**Channels**

* **Direct Sales:** To museums, cultural centers, and corporate exhibition halls.
* **B2B Partnerships:** Through Yamaha’s network and distributors of interactive exhibition technologies.
* **Licensing Model:** Option to license the software and dashboard to other robotics manufacturers.

**Pricing Model**

* **Full Solution:** Includes robot hardware + software integration + 6-month support.
* **Maintenance Subscription:** updates, monitoring, and technical support.

## 7. Finance

### Pre-operational Budget

| **Category**                          | **Own Funds (Equipo)** |
| ------------------------------------- | ---------------------: |
| **Personnel**                         |             $4,800,000 |
| **Equipment**                         |             $1,000,000 |
| **Jetson Orin Nano**                  |             $2,800,000 |
| **Software**                          |             $1,000,000 |
| **Materials**                         |               $300,000 |
| **Field Testing (Museum)**            |               $700,000 |
| **Publications / Licenses / Patents** |               $600,000 |
| **Technical Services**                |             $1,200,000 |
| **Travel**                            |               $200,000 |
| **TOTAL**                             |    **$12,800,000 COP** |

> This budget covers the complete development of the MVP, testing, and deployment of the software module for the museum robot.

### Operational Budget

Rubro | Descripción | Valor (COP / mes)
-- | -- | --
Personnel | 4 desarrolladores (estimado: $500.000 cada uno) | $2,000,000
Server hosting (Cloud) | MQTT broker + backend + DB (uso moderado) | $250,000
Software licenses | APIs STT / TTS / LLM (testing / desarrollo) | $300,000
Administrative & comms | Internet, documentación, herramientas colaborativas | $150,000
Total costos fijos |   | $2,700,000

### Variable Costs (Per Client / Museum)

Category | Description | Value (COP/unit)
-- | -- | --
Software Deployment & Setup | Installation + MQTT configuration + dashboard linking | $1,200,000
Maintenance & Support | Monthly support and updates | $300,000
LLM & API Usage | Approx. 2,000 monthly API calls | $200,000
Total Variable Cost per Client |   | $1,700,000

### Product / Service Pricing

Product or Service | Description | Price per Unit (COP)
-- | -- | --
Robot Software License (Base) | Dashboard, MQTT connection, voice pipeline | $8,000,000
Software Integration & Setup | Installation + museum configuration | $2,000,000
Maintenance Subscription | Monthly updates and monitoring | $500,000

### First Year Operation Projection

Month | Clients / Sales | Revenue (COP) | Expenses (COP) | Net (COP)
-- | -- | -- | -- | --
1 | 0 | 0 | 2,700,000 | -2,700,000
2 | 0 | 0 | 2,700,000 | -2,700,000
3 | 1 | 10,000,000 | 4,400,000 | +5,600,000
4 | 1 | 10,000,000 | 4,400,000 | +5,600,000
5 | 1 | 10,000,000 | 4,400,000 | +5,600,000
6 | 2 | 20,000,000 | 6,100,000 | +13,900,000
7 | 2 | 20,000,000 | 6,100,000 | +13,900,000
8 | 2 | 20,000,000 | 6,100,000 | +13,900,000
9 | 3 | 30,000,000 | 7,800,000 | +22,200,000
10 | 3 | 30,000,000 | 7,800,000 | +22,200,000
11 | 3 | 30,000,000 | 7,800,000 | +22,200,000
12 | 4 | 40,000,000 | 9,500,000 | +30,500,000

### Balance and Break-even Point

* **Estimated break-even point:** Month 4(After securing 2 software deployments)
* **ROI (Return on Investment):** ~185% after first operational year
* **Profitability:** The project becomes sustainable once it reaches 2–3 clients, equivalent to about 0M COP monthly revenue.

<img width="1156" height="132" alt="image" src="https://github.com/user-attachments/assets/da05ac4f-b8fb-4804-8313-9a4d960f1097" />

# Usability Testing Protocol

### Project Name

Intelligent Robot System for Yamaha Museum

### Main Objective

Evaluate the usability of the web application (admin dashboard) to ensure an effective, efficient, and satisfactory user experience for the final users (museum administrators).

##Test Logistics

###Test Description

The usability test will focus on the admin dashboard, which allows the administrator to:

* View real-time robot data (location, battery, current task).
* Edit or plan the robot’s route.
* Manage information about the motorcycles and interaction responses.
* Assess the general understanding and ease of use of the system.

### Location

Innovation Lab – Universidad EAFIT, Medellín, Colombia

### Date

Week of November 4–8, 2025

### Duration

Approximately 1 hour per session
(10 minutes setup, 40 minutes testing, 10 minutes feedback)

### Participants

Name / Role | Function during test
-- | --
Member 1 – Lead Evaluator | Directs the session, explains tasks, observes performance.
Member 2 – Observer | Records time, errors, expressions, and user comments.
Member 3 – Technical Assistant | Sets up and ensures correct operation of the system.
Member 4 – Documentation Coordinator | Records results, feedback, and user insights.
User (Simulated Museum Administrator) | Performs the assigned tasks and provides feedback.

### Equipment Used

* 1 Laptop running the web dashboard with MQTT connection
* 1 Tablet simulating the robot interface
* Wi-Fi network connection
* Observation sheets and feedback forms
* Timer or stopwatch application
* Screen recording tool (optional, with participant consent)

## Session Activity Flow

1. Test Setup

* Configure the laptop and verify access to the system.
* Prepare observation tools and documents.

2. User Contextualization

* Explain the test purpose and process.
* Clarify that the system is being evaluated, not the user.

3. Session Execution

* Present specific tasks related to the usability hypotheses.
* Record time, errors, doubts, and user reactions.

4. Closing and Feedback

* Thank the participant for their time.
* Conduct a short post-test interview and collect final feedback.

## Hypotheses, Tasks, and Questions

# | Usability Hypothesis | Task | Associated Question
-- | -- | -- | --
1 | The user can easily identify and access main dashboard sections. | Navigate through the system and locate "Robot Route," "Robot Data," and "Motorcycle Management" sections. | Was it easy to find the main sections?
2 | The user can intuitively modify the robot’s route. | Edit the robot’s route on the interactive map and save changes. | Was it clear how to modify and save a route?
3 | The user can understand the robot’s data display. | Review the robot’s real-time data (location, battery, messages). | Was the information easy to understand?
4 | The user can edit motorcycle data without help. | Access the "Motorcycle Management" section and edit one record. | Were the steps for editing clear and intuitive?
5 | The user can complete tasks without major errors or assistance. | Complete all assigned tasks without evaluator help. | Were there any moments you didn’t know how to proceed?
6 | The user perceives the system as fast and reliable. | Switch between dashboard sections and monitor response time. | How would you rate the system’s speed and stability?
7 | The visual design supports intuitive navigation. | Explore the dashboard freely and comment on its design. | Was the layout and color scheme appropriate and clear?

## Final Considerations

* Tests will be conducted in a controlled lab environment, with the possibility of a second field phase in the museum.
* Results will be analyzed using average task time, success rate, number of errors, and System Usability Scale (SUS) feedback.
* Findings will guide improvements to the dashboard design and enhance the administrator’s user experience in future iterations.

# Automated Software Testing


