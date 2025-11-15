
# OrbitCrowd — Decentralized Crowdfunding with Governance & Milestone Voting**

CosmoFund is a **decentralized crowdfunding protocol** built on the Stacks blockchain using Clarity smart contracts. It allows project creators to raise funds, while contributors gain governance rights through voting. Project success depends not just on fundraising but also on community approval, ensuring accountability and active participation.

This contract includes features such as:

* Project creation
* Funding contributions
* Voting on project success
* Controlled fund withdrawal
* Refund logic for failed projects
* Deadline extensions with built-in safeguards
* Anti-abuse checks and voting thresholds

---

# **Features Overview**

### **1. Project Creation**

Creators can launch a crowdfunding campaign with:

* A name (max 50 chars)
* Funding goal
* Deadline

The contract automatically assigns a project ID and initializes voting parameters.

### **2. Contributions**

Any user may contribute STX to an active project until its fundraising deadline.
All contributions are tracked per user.

### **3. Voting System**

Only contributors can vote. Votes open directly after the fundraising deadline and last for a set period (default 7 days).
Voting rules:

* Only one vote per contributor
* Votes counted as: “in favor” or “against”
* Thresholds must be met for funds to be released

### **4. Withdrawal of Funds (Creator)**

A creator can withdraw funds *only if*:

* Goal is reached
* Voting period has ended
* Minimum vote count is reached
* Minimum % of votes in favor is met

If all checks pass, raised funds transfer to the creator.

### **5. Refunds (Contributors)**

Refunds are allowed *only if* the project fails due to:

* Funding goal not met
* Not enough votes cast
* Vote in favor percentage not met

Each contributor receives exactly their contributed amount.

### **6. Canceling Projects**

Creators can cancel a project *only if no contributions exist*.

### **7. Deadline Extensions**

Creators may extend the deadline if:

* Project has raised ≥ 75% of its goal
* Extensions do not exceed max allowed days
* Project has not used more than 3 extensions
* Deadline has not yet passed

A deadline extension also extends the voting period accordingly.

---

# **Contract Architecture**

### **Data Maps**

* **projects** — stores each project’s metadata and state
* **contributions** — tracks user contributions
* **votes** — stores contributor votes

### **Data Variable**

* `project-nonce` — project ID counter

### **Constants & Configuration**

* Error codes
* Minimum vote thresholds
* Max extension rules
* Voting period length

---

# **Public Functions**

### **1. `submit-project (name goal deadline)`**

Creates and registers a new project.

### **2. `contribute (project-id amount)`**

Allows users to back a project with STX.

### **3. `vote (project-id in-favor)`**

Contributor voting on project approval.

### **4. `withdraw-funds (project-id)`**

Allows creators to withdraw funds if all conditions are met.

### **5. `refund (project-id)`**

Contributors claim refunds for failed projects.

### **6. `cancel-project (project-id)`**

Creator cancels an empty project.

### **7. `extend-deadline (project-id new-deadline)`**

Extends fundraising & voting deadlines.

---

# **Read-only Functions**

### **`get-project (project-id)`**

Returns project details.

### **`get-contribution (project-id contributor)`**

Returns how much a user contributed to a project.

### **`get-vote (project-id voter)`**

Returns a user’s vote.

### **`get-voting-status (project-id)`**

Returns vote tallies, percentages, and whether thresholds are met.

---

# **Security & Safeguards**

### ✔ Anti-abuse voting rules

Only contributors may vote, and only once.

### ✔ Strict withdrawal checks

Funds can only be collected if the campaign and voting succeed.

### ✔ Refund guarantees

All contributors can reclaim funds if a project does not meet requirements.

### ✔ Deadline extension limits

Extensions require sufficient progress and are capped in number and duration.

### ✔ Safe STX transfer

All transfers use `try!` to avoid silent failures.

---
