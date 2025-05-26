# 👥 User Backgrounds

Swift Signals is designed for two main user groups:

- 🏛️ **Traffic Departments**
- 🧠 **Aspiring Traffic Engineers / Hobbyists**

Both user groups share access to the core functionality, but may use different features depending on their needs.

---
# 🧩 Use Cases

## 🔐 Authentication & Account Management

All users should be able to:

- 🔓 Register, log in, and log out of their accounts
- 🛠️ Reset forgotten passwords
- 🗑️ Delete their accounts if desired


## 🛠️ Creating Simulations

Users can create a simulation of a single traffic intersection. When creating a simulation, users will:

- 🏙️ Add attributes like **name**, **location**, and **road names**
- 📊 Configure the simulation in one of two ways:

### 🧪 Manual Configuration (for hobbyists / all users)

- Choose variable parameters like:
  - 🚗 Traffic probabilities for each road
  - 🚦 Traffic light timing durations

### 📈 Data-Driven Configuration (for traffic departments)

- Upload **time-series traffic data**
- The system parses and uses this data to configure the simulation automatically


## 📉 Simulation Insights

After creating a simulation, users can:

- 🔍 View detailed metrics and statistics
- 📈 Analyze road-specific performance
- 💾 Save and revisit simulations at any time


## 🤖 Optimization Feature

Users can improve the performance of any existing simulation with a single click:

- 🧠 A **machine learning algorithm** will automatically analyze the simulation and generate **optimized traffic light timings**
- 💾 The optimized configuration is saved and linked to the original simulation
- 📊 Users are shown a **side-by-side comparison** of the original and optimized timings and metrics

---

# 📋 Formal User Stories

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
