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

| **#** | **Usability Hypothesis**                                         | **Task**                                                                                                  | **Associated Question**                                |
| ----: | ---------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| 1 | The user can easily identify and access main dashboard sections. | Navigate through the system and locate "Robot Route," "Robot Data," and "Motorcycle Management" sections. | Was it easy to find the main sections? |
| 2 | The user can intuitively modify the robot’s route. | Edit the robot’s route on the interactive map and save changes. | Was it clear how to modify and save a route? |
| 3 | The user can understand the robot’s data display. | Review the robot’s real-time data (location, battery, messages). | Was the information easy to understand? |
| 4 | The user can edit motorcycle data without help. | Access the "Motorcycle Management" section and edit one record. | Were the steps for editing clear and intuitive? |
| 5 | The user can complete tasks without major errors or assistance. | Complete all assigned tasks without evaluator help. | Were there any moments you didn’t know how to proceed? |
| 6 | The user perceives the system as fast and reliable. | Switch between dashboard sections and monitor response time. | How would you rate the system’s speed and stability? |
| 7 | The visual design supports intuitive navigation. | Explore the dashboard freely and comment on its design. | Was the layout and color scheme appropriate and clear? |


## Final Considerations

* Tests will be conducted in a controlled lab environment, with the possibility of a second field phase in the museum.
* Results will be analyzed using average task time, success rate, number of errors, and System Usability Scale (SUS) feedback.
* Findings will guide improvements to the dashboard design and enhance the administrator’s user experience in future iterations.

# Automated Software Testing

## Tools and Frameworks Used

This frontend testing setup uses the following tools:

- **Vitest** — Test runner and assertion library.
- **React Testing Library** — For rendering React components and performing DOM queries.
- **JSDOM** — Provides a simulated browser environment for tests.
- **@testing-library/jest-dom** — Adds custom DOM matchers for readable assertions.

---

## Key Configuration

- **vitest.config.ts**
  - Sets up the `jsdom` environment.
  - Defines global setup via `setupTests.ts`.
  - Configures path aliases for imports.

- **package.json**
  - Contains scripts to run tests, watch mode, and coverage reports.

---

## Test Organization

- Test files are located next to the components or utilities they test.
- Naming convention: `*.test.ts` or `*.test.tsx`.

### Current Test Files

- `utils.test.ts`
- `StatCard.test.tsx`
- `App.test.tsx`

---

## Global Test Setup

**File:** `setupTests.ts`

### Purpose

Provides global mocks and setups to ensure browser-like behavior in tests.

### Responsibilities

- Imports `@testing-library/jest-dom` for better DOM matchers (e.g., `toBeInTheDocument()`).
- Mocks **ResizeObserver**, which JSDOM lacks but some UI libraries require.
- Mocks **window.matchMedia** for responsive components.
- Stubs **HTMLCanvasElement.prototype.getContext** to avoid “Not implemented” errors.
- Stubs **URL.createObjectURL** for audio/web API compatibility.

**Result:** Components that depend on real browser APIs won’t crash during testing.

---

## Test File Details

### 1. `utils.test.ts`

**Subject:** `cn` utility (class name combiner).

#### Validations

- Concatenates class names correctly (`cn('a', 'b') → "a b"`).
- Ignores falsy values (e.g., `undefined`, `null`).
- Merges duplicate classes in a **last-wins** manner (e.g., `"px-2"` overrides `"px-4"`).

**Goal:** Ensure consistent and predictable class composition.

---

### 2. `StatCard.test.tsx`

**Subject:** `StatCard` component.

#### Checks

- Renders title, value, and icon correctly (from `lucide-react`).
- Displays the `trend` prop if provided (e.g., shows `+0.1`).

**Goal:** Verify component renders and conditional logic for UI stats.

---

### 3. `App.test.tsx`

**Subject:** Top-level `App` routing and navigation.

#### Behavior

- Mocks `./pages/RobotPage` to avoid heavy browser APIs (e.g., canvas or audio).
- Verifies routing:
  - `/` path renders correctly (no 404).
  - Invalid path shows 404 page (`Page not found`).

**Goal:** Ensure routing and fallback behavior function as expected.

---

## Areas Not Covered Yet

Potential areas for expanding test coverage:

- **Live data polling** (Dashboard and related components).
- **BatteryChart** dynamic updates and historical rendering.
- **Error and loading states** of API interactions.
- **Accessibility tests** (ARIA roles, labels).
- **Interaction tests** (user clicks, navigation actions).

### Notes for Data Fetching Tests

- Wrap components with `QueryClientProvider` (from React Query).
- Mock network requests using `fetch` or your `api.ts` module.
- Use **fake timers** for polling or low `refetchInterval` for async updates.

---

## Running Tests

### One-Time Run

```bash
npm test
```

### Watch Mode

```bash
npm run test:watch
```

### UI Mode (Web UI)

```bash
npm run test:ui
```

### Generate Coverage Report

```bash
npm run test:coverage
```

- Coverage is enabled by default for non-watch runs.
- View HTML report under `/coverage/`.

---

## Writing New Tests

### General Guidelines

- Test **behavior**, not implementation details.
- Use Testing Library queries (`screen.getByText`, `getByRole`, etc.).
- Use `await` for async UI updates.
- Mock network with `vi.spyOn(global, 'fetch')` or API layer mocks.

### For React Query Components

- Create a fresh `QueryClient` per test file.
- Wrap rendered components with `QueryClientProvider`.

#### Example Pattern

```tsx
import { render, screen } from "@testing-library/react";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import MyComponent from "@/components/MyComponent";

test("renders fetched data", async () => {
  const client = new QueryClient();
  render(
    <QueryClientProvider client={client}>
      <MyComponent />
    </QueryClientProvider>
  );
  expect(await screen.findByText("Data Loaded")).toBeInTheDocument();
});
```

---

## Troubleshooting

| Issue | Solution |
|-------|-----------|
| **Canvas / WebRTC not implemented** | Extend global mocks in `setupTests.ts`. |
| **Router navigation issues** | Use `window.history.pushState` before rendering. |
| **Flaky polling tests** | Mock API and use fake timers. |

---

## CI/CD Integration (Optional)

You can run tests in CI with:

```bash
npm ci && npm test
```

### Artifacts

- Publish `coverage/lcov-report` as a CI artifact.
- Or integrate with coverage reporting services.

---

### Test Proof

<img width="1048" height="228" alt="image" src="https://github.com/user-attachments/assets/7781791d-313d-4a2a-9cf9-1c8ba33aaf38" />


