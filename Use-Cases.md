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
