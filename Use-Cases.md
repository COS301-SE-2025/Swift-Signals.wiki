# User Backgrounds

Swift Signals is built with two distinct user groups in mind, each defined by their background, expertise, and motivation for engaging with the platform:

### Traffic Departments
These users represent official entities responsible for managing and improving road traffic infrastructure. They are typically employed by municipalities, city councils, or government transport agencies.

Characteristics:
- Operate in structured, regulatory environments.
- Possess domain knowledge in traffic engineering and urban planning.
- Prioritize reliability, accuracy, and measurable improvements in traffic flow.
- Often work within teams, requiring collaboration and role-based system access.
- Value data-driven decision-making and visual reporting to support operational planning.

### Aspiring Traffic Engineers / Hobbyists
This group includes students, academic researchers, urban planning enthusiasts, and technology hobbyists with an interest in traffic optimization and simulation.

Characteristics:
- Motivated by curiosity, learning, or personal interest in intelligent transport systems.
- Come from varied technical backgrounds, ranging from engineering to data science.
- Tend to explore systems in a self-directed, experimental manner.
- Value intuitive interfaces, transparent models, and educational insights.
- Are not bound by institutional constraints and often use the system informally.

---
# Use Cases

## UC-001: User Authentication and Account Management

---

<img width="2424" height="1106" alt="User Authentication   Management" src="https://github.com/user-attachments/assets/d8f1fa0c-9297-4dfa-936e-c7b55516ad0f" />

---

### UC-001.1: User Registration
**Actor:** New user  
**Preconditions:** User has valid email address  

**Main Success Scenario:**
1. User navigates to sign-up page  
2. System displays registration form with traffic light indicator  
3. User enters username (3-32 characters)  
4. User enters valid email address  
5. User enters password  
6. System validates all inputs in real-time  
7. User submits form  
8. System creates account and redirects to login page  

**Extensions:**
- **E1:** Username already exists → System displays error  
- **E2:** Invalid email format → System shows format requirements  
- **E3:** Weak password → System enforces strength requirements  

**Postconditions:** New user account created  

---

### UC-001.2: User Login
**Actor:** Registered user  
**Preconditions:** User has valid account credentials  

**Main Success Scenario:**
1. User navigates to login page  
2. System displays login form with interactive traffic light  
3. User enters email → Red and Yellow lights activate  
4. User enters password → Green light activates  
5. User submits form  
6. System validates credentials  
7. System generates JWT authentication token  
8. System redirects user to dashboard  

**Extensions:**
- **E1:** Invalid credentials → System displays error  
- **E2:** Authentication fails → System shows retry option  

**Postconditions:** User authenticated, session established  

---

### UC-001.3: Password Recovery
**Actor:** User with forgotten password  
**Preconditions:** User has registered email address  

**Main Success Scenario:**
1. User clicks "Forgot Password?" link  
2. System displays password recovery modal  
3. User enters registered email address  
4. System sends reset email  
5. User clicks link in email  
6. System displays password reset form  
7. User enters new password  
8. System updates password  

**Postconditions:** Password updated, user can login  

---

## UC-002: Intersection Management

---

<img width="2023" height="1770" alt="Intersection Management" src="https://github.com/user-attachments/assets/adf8477c-4218-433b-a541-28c874b87baa" />

---

### UC-002.1: Create New Intersection
**Actor:** Authenticated user  
**Preconditions:** User has valid authentication token  

**Main Success Scenario:**
1. User navigates to Intersections page  
2. User clicks "Add Intersection" button  
3. System displays creation modal with three sections:  

**General Information:**
- Intersection name input (required, unique)  
- Traffic density selection (Low/Medium/High radio buttons)  

**Location Details:**
- Address/Cross streets input (required)  
- City selection (defaults to Pretoria)  
- Province selection (defaults to Gauteng)  

**Simulation Parameters:**
- Intersection type dropdown (Traffic Light)  
- Green light duration (seconds, 1–300 range)  
- Yellow light duration (seconds, 1–60 range)  
- Red light duration (seconds, 1–300 range)  
- Vehicle speed (km/h, 1–120 range)  
- Random seed (auto-generated, editable)  

4. User configures all parameters  
5. System validates input ranges and required fields  
6. User clicks "Create Intersection"  
7. System sends POST request to `/intersections` endpoint  
8. System creates intersection in database  
9. System refreshes intersections list  

**Extensions:**
- **E1:** Validation failure → System highlights invalid fields  
- **E2:** Name conflict → System shows error message  

**Postconditions:** New intersection created  

---

### UC-002.2: Edit Existing Intersection
**Actor:** Authenticated user (owner or admin)  
**Preconditions:** Intersection exists, and user has edit permissions  

**Main Success Scenario:**
1. User clicks "Edit" button on intersection card  
2. System fetches current intersection data  
3. System populates edit modal with existing values  
4. User modifies desired parameters  
5. System validates changes  
6. User clicks "Update Intersection"  
7. System sends PATCH request to update intersection  
8. System refreshes intersections list  

**Postconditions:** Intersection updated  

---

### UC-002.3: Delete Intersection
**Actor:** Authenticated user (owner or admin)  
**Preconditions:** Intersection exists and user has delete permissions  

**Main Success Scenario:**
1. User clicks "Delete" button on intersection card  
2. System displays confirmation modal  
3. System shows warning about permanent deletion  
4. User confirms deletion  
5. System sends DELETE request  
6. System removes intersection from database  
7. System refreshes intersections list  

**Postconditions:** Intersection permanently removed  

---

### UC-002.4: Search and Filter Intersections
**Actor:** Authenticated user  
**Preconditions:** User has access to intersections list  

**Main Success Scenario:**
1. User accesses search bar on Intersections page  
2. User types search query (name)  
3. System implements real-time search with 500ms debounce  
4. System filters intersections based on query:  
   - **Name search:** Case-insensitive partial match  
   - **ID search:** Exact numeric match  
5. System displays filtered results in real-time  

**Extensions:**
- **E1:** No results found → System displays "No intersections found"  

**Postconditions:** User views filtered intersection list  

---

## UC-003: Traffic Simulation Execution

---

<img width="1997" height="1133" alt="Traffic Simulation Execution" src="https://github.com/user-attachments/assets/ee5ea309-7c58-4840-921f-5838b81d3f1b" />

---

### UC-003.1: Run Basic Simulation
**Actor:** Authenticated user with configured intersection  
**Preconditions:** Intersection exists with valid parameters  

**Main Success Scenario:**
1. User clicks "Simulate" button on intersection card  
2. System navigates to Simulation Results page  
3. System passes intersection data via React Router state  
4. System displays simulation interface with:  
   - Intersection details header  
   - Simulation visualization charts  
   - Run and Optimize buttons  
5. User clicks "Run" button  
6. System displays loading animation  
7. System executes simulation via backend API  
8. System displays results with performance metrics  

**Postconditions:** Simulation results displayed  

---

### UC-003.2: Execute Optimization
**Actor:** Authenticated user with simulation results  
**Preconditions:** Basic simulation has been executed  

**Main Success Scenario:**
1. User clicks "Optimize" button  
2. System displays optimization loading state  
3. System runs optimization algorithm via `/intersections/{id}/optimise` endpoint  
4. System displays optimized parameters alongside original  
5. System updates intersection status to "optimised"  
6. User can compare original vs. optimized configurations  
7. System displays side-by-side performance comparison  

**Extensions:**
- **E1:** No improvement found → System indicates current parameters are optimal  

**Postconditions:** Optimized parameters generated  

---

### UC-003.3: Real-time Parameter Adjustment
**Actor:** Authenticated user during simulation  
**Preconditions:** Simulation interface is active  

**Main Success Scenario:**
1. User modifies speed or density parameters  
2. System updates input fields in real-time  
3. System validates parameter ranges (0–100)  
4. System provides immediate visual feedback  
5. User can adjust parameters multiple times  
6. System enables "Run" button for new simulation  

**Postconditions:** Parameters updated, ready for new simulation  

---

## UC-004: Results Analysis and Visualization

---

<img width="1349" height="1995" alt="Results Analysis" src="https://github.com/user-attachments/assets/a8fb9a44-1c92-4591-b67a-007946cb2a47" />

---

### UC-004.1: Performance Metrics Display
**Actor:** Authenticated user with simulation results  
**Preconditions:** Simulation has been executed successfully  

**Main Success Scenario:**
1. System displays performance dashboard with:  

**Primary Metrics:**
- Average speed (km/h)  
- Average travel time (seconds)  
- Average waiting time (seconds)  
- Total vehicles processed  
- Total travel time  

**Secondary Metrics:**
- Maximum and minimum speeds  
- Vehicle count over time  
- Distance travelled per vehicle  

2. System presents metrics in multiple formats  
3. User can drill down into specific metrics  

**Postconditions:** Performance analysis available  

---

### UC-004.2: Interactive Chart Visualization
**Actor:** Authenticated user viewing simulation results  
**Preconditions:** Simulation data is available  

**Main Success Scenario:**
1. System renders multiple chart types using Chart.js:  

**Bar Charts:**
- Speed and density parameters  
- Original vs. optimized comparisons  

**Line Charts:**
- Vehicle count over time  
- Average speed trends  

**Histograms:**
- Speed distribution  
- Wait time distribution  

2. Charts feature interactive elements:  
- Hover tooltips  
- Click to expand to full-screen modal  
- Responsive design  

**Postconditions:** Interactive visualizations available  

---

## UC-005: Dashboard and Analytics

---

<img width="1759" height="2091" alt="Dashboard   Analytics" src="https://github.com/user-attachments/assets/f089f988-d4fc-4327-9558-87f0817bbcae" />

---

### UC-005.1: Overview Dashboard Display
**Actor:** Authenticated user accessing main dashboard  
**Preconditions:** User has valid authentication  

**Main Success Scenario:**
1. System displays dashboard with:  

**Summary Cards:**
- Total Intersections count  
- Active Simulations count  
- Optimization Runs count  

**Quick Action Buttons:**
- New Intersection  
- Run Simulation  
- View Map  

**Recent Simulations Table:**
- #, Intersection, Status, Actions columns  
- Color-coded status badges  
- View Details buttons  

**Traffic Density Chart:**
- Traffic-Density-based line chart (Low to High)  
- Gradient fill with smooth lines  

**Recent Intersections Section:**
- Ranked by last use  
- View All button  

2. System loads data from API endpoints  
3. System provides loading states  

**Postconditions:** Dashboard displayed with data  

---

### UC-005.2: Interactive Map Visualization
**Actor:** Authenticated user viewing map dashboard  
**Preconditions:** User has intersections with geographic data  

**Main Success Scenario:**
1. User clicks "View Map" button  
2. System opens map modal with Leaflet map  
3. System loads intersection data from API  
4. System displays intersections on map with markers  
5. User can interact with map (pan, zoom)  
6. System provides map controls  

**Postconditions:** Interactive map displayed  

---

## UC-006: User Management

---

<img width="1852" height="1010" alt="User Management" src="https://github.com/user-attachments/assets/27030ba4-4541-4fce-8cce-eed90c3aeba7" />

---

### UC-006.1: User Role Management
**Actor:** System administrator  
**Preconditions:** User has admin privileges  

**Main Success Scenario:**
1. Admin accesses Users page  
2. System displays user management interface:  

**User Table:**
- ID, Name, Email, Role, Last Login columns  
- Pagination (9 rows per page, responsive to 7 on smaller screens)  
- Edit and Delete action buttons  

**Role Definitions:**
- Admin: Full system access  
- Engineer: Simulation capabilities  
- Viewer: Read-only access  

3. Admin can modify user roles via edit interface  
4. System enforces role-based access control  

**Postconditions:** User roles managed  

---

### UC-006.2: User Account Administration
**Actor:** System administrator or user (self-management)  
**Preconditions:** User has appropriate permissions  

**Main Success Scenario:**
1. User accesses account management  
2. System displays profile information and security settings  
3. User can modify account details via edit modal  
4. System validates all changes  
5. System logs all account modifications  

**Postconditions:** Account updated  

---

## UC-007: Geographic Integration

---

<img width="1675" height="1382" alt="Geographic Integration" src="https://github.com/user-attachments/assets/1b630aa9-0fcf-45e4-a15b-6addddf33c07" />

---

### UC-007.1: Map-Based Intersection Selection
**Actor:** Authenticated user creating simulations  
**Preconditions:** User has internet connection for map services  

**Main Success Scenario:**
1. User accesses Map tab in simulation creation  
2. System loads OpenStreetMap tiles via Leaflet  
3. System displays interactive map with controls  
4. User clicks on map at desired location  
5. System processes click coordinates  
6. System calls Overpass API to find nearest intersection  
7. System snaps to nearest valid intersection  
8. System displays intersection details  
9. System adds intersection to selected list  

**Extensions:**
- **E1:** No intersection found → System uses exact coordinates  
- **E2:** API timeout → System shows retry option  

**Postconditions:** Geographic locations captured  

---

### UC-007.2: Street Search and Intersection Finding
**Actor:** Authenticated user searching for locations  
**Preconditions:** User has internet connection  

**Main Success Scenario:**
1. User accesses Search tab in simulation creation  
2. User enters location search query  
3. System calls Nominatim API for geocoding  
4. System displays search results with addresses  
5. System processes results to find intersections  
6. System calls Overpass API for detailed intersection data  
7. System displays found intersections  
8. User can select intersections from results  

**Postconditions:** Intersections found and available for selection  

---

## UC-008: Help and Support Features

---

<img width="1035" height="556" alt="image" src="https://github.com/user-attachments/assets/1f35dc9f-dc13-436a-a96b-22a7c7af1124" />

---

### UC-008.1: Manage Help Menu
**Actor:** Authenticated user  
**Preconditions:** User is viewing any page within the Swift Signals application  

**Main Success Scenario:**
1. User clicks the "HELP" button on the side of the screen  
2. System slides the Help Menu into view  
3. User clicks the "X" button inside the Help Menu  
4. System hides the Help Menu by sliding it out of view  

**Postconditions:**
- On success: The visibility of the Help Menu is toggled (opened or closed)  

---

### UC-008.2: Use Swift Chat
**Actor:** Authenticated user  
**Preconditions:** User must be logged in and Help Menu is open  

**Main Success Scenario:**
1. User clicks the "Swift Chat" tab  
2. System sends a "WELCOME" event to the backend and displays a welcome message from the chatbot  
3. User types a question in the text input field  
4. User presses Enter or clicks "Send"  
5. System displays the user’s message in the chat window and sends the query to the Dialogflow backend  
6. System displays a "typing" indicator  
7. System receives a response from the backend  
8. System displays the bot’s response in the chat window  

**Extensions:**
- **E1: User Interacts with Quick Reply**  
   1. Bot response includes quick reply buttons  
   2. User clicks a quick reply  
   3. System sends payload to backend as a new query  
   4. Use case resumes from step 6  
- **E2: Chatbot Initiates Tutorial**  
   1. Backend detects intent `start.tutorial`  
   2. Response includes tutorial action  
   3. System triggers UC-008.4: Take Interactive Tutorial  
- **E3: Backend Connection Fails**  
   1. System request to backend fails (e.g., network/server issue)  
   2. System displays error message ("Sorry, I'm having trouble connecting.")  
   3. Use case ends  

**Postconditions:**
- On success: User receives chatbot response and/or quick reply options  
- On failure: System displays error message, no bot response  

---

### UC-008.3: Access General Help
**Actor:** Authenticated user  
**Preconditions:** Help Menu is open  

**Main Success Scenario (Browse FAQs):**
1. User clicks "General Help" tab  
2. System displays "Tutorials" and "Frequently Asked Questions" sections  
3. User clicks "Frequently Asked Questions" header  
4. System expands to show FAQ list  
5. User clicks a question  
6. System expands to show the answer  

**Extensions:**
- **E1: User Launches a Tutorial**  
   1. User clicks "Tutorials" header  
   2. System expands to show available tutorials  
   3. User clicks a specific tutorial (e.g., "Dashboard Tutorial")  
   4. System triggers UC-008.4: Take Interactive Tutorial  

**Postconditions:**
- On success: User finds relevant help information or launches a tutorial  

---

### UC-008.4: Take Interactive Tutorial
**Actor:** Authenticated user  
**Preconditions:** Tutorial has been requested by chatbot or General Help menu  

**Main Success Scenario:**
1. System closes Help Menu  
2. System displays an overlay and highlights the first UI element with a tooltip  
3. User reads tooltip and clicks "Next"  
4. System highlights next UI element in the sequence  
5. Steps 3–4 repeat until final step  
6. User clicks "Close" on final tooltip  
7. System removes overlay and tooltips  

**Extensions:**
- **E1: Navigation Required**  
   1. System detects user not on correct page  
   2. System displays confirmation popup ("Navigate to correct page?")  
   3. User clicks "Yes"  
   4. System navigates to required page  
   5. Use case resumes from step 1  
- **E2: User Declines Navigation**  
   1. In step 3 of E1, user clicks "No"  
   2. System closes popup and aborts tutorial  
- **E3: User Aborts Tutorial**  
   1. At any step, user clicks "Close" on tooltip  
   2. System immediately removes overlay and tooltips  

**Postconditions:**
- On success: User is guided through all tutorial steps  
- On failure: Tutorial does not start or is aborted  

---

# Formal User Stories

### Login Screen

#### Login Form Functionality
- Given I am on the login page, I should see a form with fields for username and password.
- When I enter text in the username field, the input should update the username state.
- When I enter text in the password field, the input should update the password state.
- When I submit the form with both fields filled, the system should log the input values and redirect me to the dashboard page.
- When I submit the form with either field empty, the system should display a console message indicating that all fields must be filled.

#### Traffic Light Indicator
- Given I am on the login page, I should see a traffic light component with red, yellow, and green lights.
- When the username field is empty, the red and yellow lights should appear inactive (dimmed with a neutral border).
- When I enter text in the username field, the red and yellow lights should activate (bright with a glowing effect and distinct border).
- When I enter text in the password field, the green light should activate (bright with a glowing effect and distinct border).
- The traffic light should have a modern, visually appealing design with smooth transitions and shadow effects.

#### Forgot Password Modal
- Given I am on the login page, I should see a "Forgot Password?" link.
- When I click the "Forgot Password?" link, a modal should appear with an email input field and "Cancel" and "Send Reset Link" buttons.
- When I enter an email and click "Send Reset Link," the system should log the email and close the modal.
- When I click "Cancel," the modal should close without logging any data.
- The modal should be styled consistently with the login page and appear centered with a semi-transparent background.

#### Navigation
- Given I am on the login page, I should see a "Register Here" link.
- When I click the "Register Here" link, I should be redirected to the signup page.
- When I successfully submit the login form, I should be redirected to the dashboard page.

#### Visual and Accessibility Requirements
- The login page should have a responsive design, adapting to mobile and desktop screens.
- The page should include a logo and a welcome message ("Welcome to Swift Signals") at the top.
- Form inputs should have accessible labels (e.g., using sr-only for screen readers).
- The traffic light and form elements should use Tailwind CSS for consistent styling.
- The page should use a light color scheme with a gradient background and shadow effects for a modern look.

### Sign-Up Screen

#### Sign-Up Form Functionality
- Given I am on the sign-up page, I should see a form with fields for username, email, and password.
- When I enter text in the username field, the input should update the username state.
- When I enter text in the email field, the input should update the email state.
- When I enter text in the password field, the input should update the password state.
- When I submit the form with all fields filled, the system should log the input values and redirect me to the login page.
- When I submit the form with any field empty, the system should display a console message indicating that all fields must be filled.

#### Traffic Light Indicator
- Given I am on the sign-up page, I should see a traffic light component with red, yellow, and green lights.
- When the username field is empty, the red light should appear inactive (dimmed with a neutral border).
- When I enter text in the username field, the red light should activate (bright with a glowing effect and distinct border).
- When I enter text in the email field, the yellow light should activate (bright with a glowing effect and distinct border).
- When I enter text in the password field, the green light should activate (bright with a glowing effect and distinct border).
- The traffic light should have a modern, visually appealing design with smooth transitions and shadow effects.

#### Navigation
- Given I am on the sign-up page, I should see a "Login here" link.
- When I click the "Login here" link, I should be redirected to the login page.
- When I successfully submit the sign-up form, I should be redirected to the login page.

#### Visual and Accessibility Requirements
- The sign-up page should have a responsive design, adapting to mobile and desktop screens.
- The page should include a logo and a welcome message ("Welcome to Swift Signals") at the top.
- Form inputs should have accessible labels (e.g., using sr-only for screen readers).
- The traffic light and form elements should use Tailwind CSS for consistent styling.
- The page should use a light color scheme with a gradient background and shadow effects for a modern look.

### Dashboard Screen

#### Summary Cards
- Given I am on the dashboard page, I should see three summary cards displaying:
- - Total Intersections (e.g., "24") with a road icon.
- - Active Simulations (e.g., "8") with a play icon.
- - Optimization Runs (e.g., "156") with a chart line icon.
- Each card should have a consistent design with Tailwind CSS styling, including icons in distinct colors (blue, green, purple) and a clean layout.

#### Quick Actions
- Given I am on the dashboard page, I should see three quick action buttons:
- - "New Intersection" with a plus icon.
- - "Run Simulation" with a play icon.
- - "View Map" with a map icon.
- Each button should have a distinct background color (indigo, green, purple) and hover effects.
- Clicking the buttons should be clickable but currently log no action (placeholder functionality).

##### Recent Simulations Table
- Given I am on the dashboard page, I should see a table listing recent simulations with columns for:
- - ID (e.g., "#1234").
- - Intersection (e.g., "Main St & 5th Ave").
- - Status (e.g., "Complete", "Running", "Failed").
- - Actions (e.g., "View Details" button).
- The status should display with color-coded badges (green for Complete, yellow for Running, red for Failed).
- The "View Details" button should be styled as a clickable link but currently log no action.

#### Traffic Volume Chart
- Given I am on the dashboard page, I should see a line chart displaying traffic volume over time (e.g., 6 AM to 10 AM).
- The chart should use Chart.js with a gradient fill (red-to-transparent), smooth line tension, and customized tooltips styled with Tailwind CSS colors.
- The chart should be responsive, with no grid lines on the x-axis, light grid lines on the y-axis, and formatted tick labels.
- The chart should clean up properly when the component unmounts to prevent memory leaks.

#### Top Intersections Section
- Given I am on the dashboard page, I should see a section listing the top intersections by vehicle volume (e.g., "Main St & 5th Ave: 15,000 vehicles").
- The section should include an "Avg Daily Volume" summary (e.g., "12,000 vehicles").
- The data should be displayed in a clean, bordered list with Tailwind CSS styling.

#### Visual and Accessibility Requirements
- The dashboard should include a Navbar at the top and a Footer at the bottom, consistent with the application's design.
- The page should have a responsive layout, adapting to mobile and desktop screens using a grid system for larger screens.
- The page should use a light background (gray-100) with dark mode support (gray-900).
- All text, including headings, should be styled with Tailwind CSS for consistency and readability.
- The chart and table should be accessible, with clear labels and color contrasts suitable for screen readers and visual clarity.

### Intersections Page

#### Search Functionality
- Given I am on the intersections page, I should see a search bar with a placeholder text "Search by Name or ID...".
- When I type in the search bar, the list of intersections should dynamically filter to show only those matching the search query by name (case-insensitive) or ID.
- The search bar should include a search icon (from Lucide React) positioned on the right side.
- The search bar should be styled with Tailwind CSS, including a border, rounded edges, and a focus ring in red.

#### Intersection List
- Given I am on the intersections page, I should see a list of intersection cards, each displaying:
- - ID (e.g., "1").
- - Name (e.g., "Main St & 1st Ave").
- - Location (e.g., "Pretoria CBD").
- - Lanes (e.g., "4-way, 2 lanes each").
- Each card should be rendered using the IntersectionCard component and support three actions: Simulate, Edit, and Delete.
- Clicking the Simulate, Edit, or Delete buttons should log a corresponding message to the console (e.g., "Simulate 1", "Edit 1", "Delete 1").
- If no intersections match the search query, the list should display no cards.

#### Add Intersection Button
- Given I am on the intersections page, I should see an "Add Intersection" button styled in red (bg-red-700, hover:bg-red-800).
- Clicking the button should log "Add Intersection" to the console (placeholder functionality).
- The button should be positioned to the right of the search bar in the top bar.

#### Visual and Accessibility Requirements
- The intersections page should include a Navbar at the top, consistent with the application's design.
- The page should have a responsive layout, adapting to mobile and desktop screens, with a maximum width of 6xl (Tailwind CSS) and padding.
- The page should use a light background (gray-100) with a scrollable container for the intersection list.
- The search bar should have an accessible placeholder and be usable with screen readers.
- Intersection cards should be spaced vertically and styled with Tailwind CSS for consistency and readability.
- The search icon should be clearly visible and properly aligned within the search bar.

### Simulations Page

#### Simulation and Optimization Tables
- Given I am on the simulations page, I should see two tables: one for "Recent Simulations" and one for "Recent Optimizations".
- Each table should display columns for:
- - Simulation ID (e.g., "SIM001").
- - Intersection (e.g., "Main St & 1st Ave").
- - Avg Wait Time (e.g., "45.2").
- - Throughput (e.g., "1200").
- - Graph (bar chart comparing wait time and throughput).
- - Status (e.g., "Complete", "Running", "Failed").
- - Actions (View Results and Delete buttons).
- The status should display with color-coded badges (green for Complete, yellow for Running, red for Failed).
- The bar chart should use Chart.js with gradient fills (green for wait time, blue for throughput), no axis labels, and modern styling (rounded bars, tooltips).
- Clicking "View Results" should trigger an alert with the simulation ID (e.g., "Viewing results for simulation SIM001").
- Clicking "Delete" should trigger an alert with the simulation ID (e.g., "Deleting simulation SIM001").
- Each table should support pagination with 4 rows per page, displaying "Prev", page numbers, and "Next" buttons styled with Tailwind CSS gradients.

#### Filtering by Intersection
- Given I am on the simulations page, each table should have a dropdown to filter by intersection or "All Intersections".
- Selecting an intersection should filter the table to show only simulations/optimizations for that intersection and reset the page to 0.
- The dropdown should list all unique intersections from the respective table’s data, plus "All Intersections".

#### New Simulation/Optimization Modal
- Given I am on the simulations page, I should see a "New Simulation" button for the simulations table.
- Clicking "New Simulation" should open a modal titled "New Simulation" (or "New Optimization" for future functionality).
- The modal should include:
- - A text input for "Simulation Name".
- - A textarea for "Simulation Description".
- - An intersection selection section with three tabs: List, Search, and Map.
- List Tab: Displays a dropdown of available intersections (from both tables’ data). Selecting an intersection adds it to the selected intersections list.
- Search Tab: Allows typing a location and clicking "Add" to include it in the selected intersections list.
- Map Tab: Displays an interactive Leaflet map centered at [-26.2041, 28.0473] (South Africa) with zoom level 6. Clicking the map places a marker, logs coordinates, and adds them as an intersection to the selected list.
- Selected intersections should appear as removable pills (with a cross button) styled with Tailwind CSS.
- Clicking "Create" should validate that a name and at least one intersection are provided, log the data, clear the form, and navigate to /simulation-results with the data.
- Clicking "Cancel" or the close button (cross) should close the modal without saving.
- The modal should have a semi-transparent background, dark mode support, and Tailwind CSS styling.

#### Visual and Accessibility Requirements
- The page should include a Navbar at the top and a Footer at the bottom, consistent with the application's design.
- The page should have a responsive layout, using a two-column grid for medium and larger screens, and a single-column layout for mobile.
- The page should use a light background (gray-100) with dark mode support (gray-900).
- Tables, inputs, and buttons should be styled with Tailwind CSS for consistency and readability.
- The map should use OpenStreetMap tiles with proper attribution.
- All inputs and interactive elements (dropdowns, buttons, map) should be accessible, with clear labels and sufficient contrast for screen readers and visual clarity.
- Font Awesome icons (eye for View, trash for Delete) should be used in the table action buttons.

### Simulation Results Page

#### Simulation Data Display
- Given I am on the simulation results page, I should see the simulation's name, description, and intersections passed from the previous page via react-router-dom state.
- The simulation name should be displayed as a large, bold heading with a teal-to-emerald gradient.
- The description should be a paragraph in gray text.
- Intersections should appear as clickable pills with a teal border and hover effects, styled using Tailwind CSS.
- If no simulation data is available (e.g., no state passed), a "Loading..." message should display in the center.

#### Simulation Visualization Section
- Given I am on the simulation results page, I should see a "Simulation Visualization" section with:
- - A bar chart displaying speed and density parameters (default: speed=50, density=30) using Chart.js.
- - The chart should have green bars (#34D399, #10B981), no legend, and customized tooltips with a dark background.
- - Axes should display "Parameter" (x) and "Value" (y, 0-100 range) with light grid lines and bold labels.
- - The section should include input fields for adjusting speed and density (number inputs, 0-100 range).
- - Input fields should be styled with Tailwind CSS, using a gray background and teal focus ring.
- - A "Run" button should toggle a "Running..." state for 2 seconds when clicked, disabling itself during this period.
- - An "Optimize" button should adjust optimized parameters (increase speed by 20 up to 100, decrease density by 10 down to 0).
- - Clicking the chart should open a full-screen modal displaying the same chart with a title ("Simulation Visualization").

#### Optimized Visualization Section
- Given I am on the simulation results page, I should see an "Optimized Visualization" section with:
- - A bar chart displaying optimized speed and density parameters (default: speed=70, density=20) using Chart.js.
- - The chart should have blue bars (#3B82F6, #2563EB), no legend, and customized tooltips with a dark background.
- - Axes should match the simulation chart's configuration.
- - The section should include input fields for adjusting optimized speed and density (number inputs, 0-100 range).
- - Input fields should match the simulation section’s styling.
- - A "Run" button should toggle a "Running..." state for 2 seconds when clicked, disabling itself during this period.
- - Clicking the chart should open a full-screen modal displaying the same chart with a title ("Optimized Visualization").

#### Full-Screen Chart Modal
- Given I click a chart in either visualization section, a full-screen modal should appear with:
- - The selected chart (simulation or optimized) rendered at full size using Chart.js.
- - A title matching the chart type ("Simulation Visualization" or "Optimized Visualization").
- - A close button (cross) in the top-right corner to exit the modal.
- - The modal should have a semi-transparent black background and be centered with a maximum width of 7xl.
- - Charts should clean up properly when the modal closes to prevent memory leaks.

#### Visual and Accessibility Requirements
- The page should include a Navbar at the top and a dynamic Footer at the bottom, consistent with the application’s design.
- The page should have a responsive layout, using a two-column grid for medium and larger screens and a single-column layout for mobile.
- The page should use a dark gradient background (gray-900 to black) with light text for readability.
- Charts, inputs, and buttons should be styled with Tailwind CSS, including gradients, shadows, and hover effects.
- Input fields should have accessible labels and be constrained to valid ranges (0-100).
- All interactive elements (buttons, charts, inputs) should have sufficient contrast and be usable with screen readers.

### Users Page

#### Users Table Display
- Given I am on the users page, I should see a table displaying user data with columns for:
- - ID (e.g., "1").
- - Name (e.g., "John Doe").
- - Email (e.g., "email@email.com").
- - Role (e.g., "Admin", "Engineer", "Viewer").
- - Last Login (e.g., "2025-05-13 09:00").
- The table should be rendered using the UsersTable component, passing the current page’s user data and handlers for Edit and Delete actions.
- Clicking the Edit button for a user should log "Edit user [ID]" to the console.
- Clicking the Delete button for a user should log "Delete user [ID]" to the console.

#### Pagination
- Given I am on the users page, I should see pagination controls below the table, including:
- - A "Previous" button with a left arrow icon, disabled on the first page.
- - Numbered page buttons, showing up to 5 pages (first, last, and up to 3 around the current page).
- - An ellipsis ("...") for skipped page numbers when there are more than 5 pages.
- - A "Next" button with a right arrow icon, disabled on the last page.
- - Clicking a page number should display the corresponding user data slice (9 or 7 rows per page, depending on screen size).
- - Clicking "Previous" or "Next" should navigate to the adjacent page, updating the table data.
- - Pagination buttons should be styled with Tailwind CSS, with the active page highlighted in blue and hover effects on others.

#### Responsive Row Adjustments
- Given I am on the users page, the table should display 9 rows per page by default.
- When the screen size is 1400px or smaller and 800px or shorter, the table should display 7 rows per page, resetting to the first page.
- The row adjustment should occur dynamically when the window size changes, using a media query listener.
- The total number of pages should update automatically based on the number of users and rows per page.

#### Visual and Accessibility Requirements
- The page should include a Navbar at the top, consistent with the application’s design.
- The page should have a responsive layout, with a maximum width of 6xl (Tailwind CSS) and padding for content.
- The page should use a light background (gray-100) for a clean appearance.
- The table and pagination controls should be styled with Tailwind CSS for consistency and readability.
- Pagination buttons should have accessible labels (e.g., "Previous page", "Next page") and use SVG icons for arrows.
- The table should be accessible, with proper semantic structure and support for screen readers (handled by the UsersTable component).

### Authentication

- As a **user**,  
  I want to **register, log in, and manage my account**,  
  so that I can **use the system securely and privately**.

- As a **user**,  
  I want to **reset my password** if I forget it,  
  so that I can **regain access** to my account.


### Simulation Creation

- As a **user**,  
  I want to **create a new simulation** with basic intersection details,  
  so that I can **model traffic behavior**.

- As a **user**,  
  I want to **manually configure** traffic flow probabilities and light timings,  
  so that I can **experiment with different traffic patterns**.

- As a **traffic department user**,  
  I want to **upload real-world traffic data**,  
  so that the **system can create simulations based on actual conditions**.


### Simulation Insights

- As a **user**,  
  I want to **view performance metrics** for each simulation,  
  so that I can **understand and evaluate the traffic behavior**.


### Optimization

- As a **user**,  
  I want to **optimize my simulation's timing**,  
  so that I can **observe what timing's best suit my simulation**

- As a **user**,  
  I want to **compare the original and optimized configurations**,  
  so that I can **see how the optimization has improved** traffic flow.
