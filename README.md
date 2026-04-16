# Projeto-GrandPrix

Create a mobile application UI/UX for an intelligent port logistics management system designed for large-scale industrial port operations.

The app must prioritize:
- Operational efficiency
- Real-time decision making
- Safety in critical environments
- High usability while in motion (drivers/operators)

-----------------------------------
🎯 MAIN STRUCTURE
-----------------------------------

The main screen must be dominated by a real-time interactive map occupying ~70–80% of the screen.

IMPORTANT:
- Use a port layout (industrial logistics environment)
- If a custom map is available, render ONLY the selected operational area (highlighted region)
- Simulate real road paths within the port

-----------------------------------
🗺️ INTERACTIVE MAP FEATURES
-----------------------------------

1. Vehicles displayed with distinct icons:
   - Cars (light vehicles)
   - Buses
   - Trucks
   - Container trucks
   - Heavy equipment

2. Vehicle interaction:
   - Tap on a vehicle → show:
     - Vehicle type
     - Cargo type
     - Current route (e.g. “Vehicle X heading to Route Y”)
     - Speed
     - Estimated arrival time

3. Dynamic routing:
   - Routes must adapt in real time
   - Avoid collisions and route conflicts
   - Optimize flow automatically

4. Road restrictions:
   - Some areas are restricted based on operator role
   - If user attempts access:
     - Show message:
       "You do not have authorization to access this area"
     - Trigger alarm sound
     - Notify control center
     - Notify supervisor

5. Traffic indicators:
   - Low (green)
   - Medium (yellow)
   - High (red)

6. Blocked routes:
   - Show visually on map
   - Display expected release time
   - Notify when route is cleared

-----------------------------------
📍 TOP BAR (FIXED)
-----------------------------------

Display:
- Operator name
- Operator role (access control)
- Vehicle type
- Cargo type
- Operation status
- Real-time notification icon (with badge)

-----------------------------------
📊 BOTTOM PANEL
-----------------------------------

Display dynamically:
- Current allowed speed (based on traffic)
- Traffic level
- Estimated travel time

-----------------------------------
🚨 EMERGENCY BUTTON
-----------------------------------

Large, fixed red button (high visibility)

On press:
- Open selector:
  - Accident
  - Mechanical failure
  - Support request

System behavior:
- Automatically block affected route
- Recalculate routes for all vehicles
- Notify control center

-----------------------------------
🎤 VOICE COMMAND SYSTEM
-----------------------------------

Include voice interaction buttons:
- Request vehicle
- Call maintenance
- Contact team

Must simulate voice input behavior

-----------------------------------
🔔 SMART NOTIFICATIONS
-----------------------------------

- Appear automatically (no click needed)
- Stay visible for ~10 seconds
- Include sound alert
- Must not require interaction (driver safety)

Examples:
- Route blocked
- Route recalculated
- Weather alert
- Operation updates

-----------------------------------
📜 NOTIFICATION HISTORY
-----------------------------------

- Accessible via side swipe (drawer)
- Show timeline of alerts

-----------------------------------
🚗 VEHICLE ANIMATION
-----------------------------------

- Animate operator vehicle moving along route
- Smooth real-time simulation

-----------------------------------
🔁 DYNAMIC EVENTS SIMULATION
-----------------------------------

Simulate:
- Obstacle appearing
- Route recalculation
- Notification triggered
- Central system being notified

-----------------------------------
👤 USER PROFILE
-----------------------------------

Accessible via avatar click

Display:
- Name
- Role
- Work shift
- Start/end time

-----------------------------------
💬 COMMUNICATION SYSTEM
-----------------------------------

- Chat interface
- Support audio messages

-----------------------------------
🌧️ WEATHER SYSTEM
-----------------------------------

Simulate weather alerts:
- Heavy rain
- Strong winds

Behavior:
- Automatically restrict risky areas
- Reroute vehicles avoiding those zones
- Notify operators

-----------------------------------
🎨 DESIGN STYLE
-----------------------------------

Inspired by:
- Waze
- Google Maps

But adapted for:
- Industrial environment
- Logistics operations

Use:
- Dark/neutral colors
- High contrast elements
- Clear hierarchy
- Large touch targets

Must feel:
- Robust
- Safe
- High-tech
- AI-driven

-----------------------------------
🤖 AI BEHAVIOR (IMPORTANT)
-----------------------------------

The system must simulate AI features:
- Dynamic route optimization
- Traffic pattern learning
- Automatic decision making
- Impact minimization of unexpected events

-----------------------------------
🧪 TEST SCENARIO
-----------------------------------

Simulate:
1. Vehicle moving on route
2. After a few seconds:
   - Obstacle appears
   - Notification triggers (with sound)
   - Route changes automatically
3. Notification remains visible for 10 seconds
4. Central system receives update

-----------------------------------
⚙️ SYSTEM GOAL
-----------------------------------

Deliver a highly interactive, real-time, intelligent logistics interface that supports critical decision-making in industrial port operations.
