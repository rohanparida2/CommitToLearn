# AI Agents

## 1. Overview of AI Agents

### 1.1 What Are AI Agents?

AI agents are software systems that can perceive information, make decisions, and take actions to achieve a specific goal.

Unlike a simple chatbot that only generates responses, an AI agent can potentially plan, use tools, interact with systems, and perform tasks autonomously.

### 1.2 Characteristics of AI Agents

Key characteristics include:

- **Autonomy** → Can perform tasks with limited human intervention.
- **Goal-oriented** → Works toward a specific objective.
- **Perception** → Collects information from its environment.
- **Decision-making** → Determines what action to take.
- **Reasoning** → Uses available information to solve problems.
- **Action** → Performs tasks using tools or systems.
- **Learning** → Some agents can improve based on experience.

### 1.3 Common Use Cases for AI Agents

AI agents can be used for:

- Customer service
- Personal assistants
- Data analysis
- Research
- Software development
- Cybersecurity
- Financial analysis
- Healthcare assistance
- Workflow automation
- Recommendation systems

### 1.4 Activity: Identify Key Use Cases for AI Agents

Examples:

- **Customer service agent** → Handles customer queries.
- **Coding agent** → Writes and debugs code.
- **Research agent** → Searches and summarizes information.
- **Data analysis agent** → Analyzes datasets and generates insights.
- **Personal assistant** → Manages tasks and schedules.

## 2. AI Agent Types and Their Applications

### 2.1 Types of AI Agents

AI agents can be categorized based on how they make decisions and respond to their environment.

#### 2.1.1 Goal-Based AI Agents

Goal-based agents select actions based on whether those actions help them achieve a specific goal.

**Example:** A navigation agent has the goal of reaching a destination and selects a suitable route.

**Key idea:** `Goal → Plan → Action`

#### 2.1.2 Utility-Based AI Agents

Utility-based agents consider multiple possible actions and select the one that provides the highest overall benefit or utility.

They don't simply ask, "Will this achieve the goal?" but also, "Which option is the best?"

**Example:** A navigation agent may choose a route based on time, distance, traffic, and fuel consumption.

**Key idea:** `Goal + Preferences/Costs → Best Action`

### 2.2 Learning AI Agents

Learning agents improve their performance by learning from experience, feedback, or new data.

They can adapt their behavior based on what they learn.

**Example:** A recommendation system learns from a user's previous choices to provide better recommendations.

Main components of a learning agent:

- **Performance element** → Performs the task.
- **Learning element** → Improves the system.
- **Critic** → Provides feedback.
- **Problem generator** → Suggests new experiences/actions for learning.

### 2.3 How Do These Types of AI Agents Differ?

| Agent type | Main focus | Example |
| --- | --- | --- |
| Goal-based | Achieving a specific goal | Navigation to a destination |
| Utility-based | Choosing the best option | Fastest + cheapest route |
| Learning | Improving through experience | Recommendation system |

### 2.4 Activity: Categorize the Types of AI Agents and Their Real-World Applications

- **Goal-based agent** → GPS finding a route to a destination.
- **Utility-based agent** → Ride-booking system selecting the best ride based on price, time, and distance.
- **Learning agent** → Netflix/YouTube-style recommendation system learning user preferences.

## 3. How Do AI Agents Work?

### 3.1 Components of an AI Agent

An AI agent generally consists of:

- **Environment** → The world/system in which the agent operates.
- **Sensors/Input** → Collect information from the environment.
- **Reasoning/Decision-making** → Processes information and decides what to do.
- **Tools** → External resources the agent can use.
- **Memory** → Stores relevant information or previous interactions.
- **Actuators/Actions** → Performs actions in the environment.
- **Goal** → Defines what the agent is trying to achieve.

### 3.2 AI Agent Workflow

A typical workflow is:

1. Perceive → Collect information.
2. Understand → Analyze the information.
3. Plan → Decide what needs to be done.
4. Act → Execute the selected action.
5. Observe → Check the result.
6. Repeat → Continue until the goal is achieved.

**Simple flow:** `Input → Reason → Plan → Act → Observe → Repeat`

### 3.3 Example: AI Agent Workflow

Suppose an AI agent is asked:

> "Find me the cheapest flight to Delhi next Monday."

- **Perceive** → Understands the request.
- **Plan** → Determines that flight-search information is needed.
- **Use tools** → Searches available flights.
- **Evaluate** → Compares prices and timings.
- **Act** → Selects the suitable flight.
- **Respond** → Provides the recommendation.

### 3.4 Activity: Describe How AI Agents Perform Tasks

AI agents perform tasks by understanding a goal, collecting relevant information, reasoning about possible actions, planning a solution, using available tools, executing actions, and observing the results. They can repeat this process until the desired goal is achieved.
