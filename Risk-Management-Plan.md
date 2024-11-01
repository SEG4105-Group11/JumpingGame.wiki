# Risk Management Objective

This risk management plan is set to outline any uncertainties that can positively or negatively affect the achievement of our project objectives.

We will use this document to identify the potential risks with our project, identify potential causes and effects of defined risks, and outline a risk mitigation strategy with effort estimates, risk owners, and a risk review timeline.


# Risk Inventory

- Unrealistic Deadlines
- Team Member's Other Time Commitments
- Changes done based on stakeholder feedback
- Bugs 
- Not enough testing


# Risk Breakdown

| Risk | Description |
| ---- | ----------- |
| Unrealistic Deadlines | There's a lot of functionality to implement in a short period of time |
| Team Member's Other Time Commitments | Team members have time commitments towards other courses, capstone, and personal life |
| Changes done based on stakeholder feedback | Stakeholder feedback might require major changes, we might not have enough time to complete changes even though they are critical |
| Bugs | Our changes could potentially cause bugs in the system |
| Not enough testing | Due to tight timing, we might not have enough time for testing<br/>We also don't have the time to build unit tests, so we rely on manual test cases which disables us to know our code coverage and our testing is based on what the tester tests |


# Effort Estimates

| Risk | Mitigation | Effort estimation | Justification | 
| ---- | ---------- | ----------------- | ------------- |
| Team Member's Other Time Commitments | Assign more work to compensate for the unavailability of the team member | 3 hours | If a team member is not able to complete their assigned tasks because of other commitments, we will hold a few meetings to discuss the new task assignment policies |
| Bugs | Debug Sprint | 0.5 week | Focus on fixing all the bugs encountered initially slows down progress and hurts the team's ability to deliver software at a fast pace. If software defects start to hinder our ability to make forward progress, we will dedicate a full sprint to close all the problematic bugs. |
| Not enough testing | Testing Sprint | 0.5 week | Similar to fixing bugs, writing tests initially slows down progress tremendously and is a major maintenance burden. If major bugs start to become more frequent, we will dedicate half a week to write the essential integration and unit tests. |


# Risk Owner Assignments

| Member | Assignment |
| ------ | ---------- |
| Ben | <ul><li>Unrealistic Deadlines</li><li>Team Member's Other Time Commitments</li></ul> |
| Mathew | <ul><li>Changes done based on stakeholder feedback</li><li>Bugs</li></ul> | 
| Gaith | <ul><li>Not enough testing</li></ul> |


# Risk Timeline
| Risk | Mitigation Task | Risk Review | 
| ---- | --------------- | ----------- |
| Team Member's Other Time Commitments | Hold a reorganization meeting with the development team and assign new roles | Post Sprint #2 |  
| Unrealistic Deadlines | Reduce the amount of work in future sprints | Post Sprint #2 |
| Bugs | Hold a debugging sprint | Post Sprint #3 |
| Not enough testing | Hold a testing sprint | Post Sprint #3 | 


# Dependencies and Triggers
Testing and Bugs are dependent on the "unrealistic deadlines" risk, because if we are unable to complete the project, then how could we test and identify bugs.

Changes done based on stakeholder feedback is dependent on unrealistic deadlines.


# Resolution Criteria

| Risk                  | Resolution Criteria |
| --------------------- | ------------------- |
| Unrealistic Deadlines | <p>Our project goals are modified so that we have work which is suitable for the deadlines.</p><p>For example, we confirm that our project only needs 40 hours of DEV Work at the most given that we only have 40 DEV hours for this project.</p><p>This way, we can have a very high likelihood of success</p> |
| Team Member's Other Time Commitments | <p>We have every team member (DEV and Product Owner and Scrum Master) to allocate a fixed amount of weekly hours and have them schedule their days beforehand to fit the working hours for this project.</p><p>That way we don't have to worry about someone not being able to get work done due to them needing to take their pet dolphin for a swim</p> |
| Changes done based on stakeholder feedback | <p>We ask for stakeholder feedback midway through every sprint (every thursday).</p><p>This way we can work based on stakeholder feedback quickly opposed to waiting towards the end of the project (about sprint week 2) to ask for feedback</p> |
| Bugs | <p>We manually test every additional method/function we add to our code, this way we can identify bugs early on and fix them.</p><p>We also have a higher chance of identifying and fixing the bugs before they are integrated with the rest of the system</p> |
| Not enough testing | <p>Write test cases for every functionality, review test cases by all team members and stakeholders to ensure maximum coverage of functionality.</p><p>Test all test cases 10 times to ensure consistency in results</p> |


# Review and Approval

Akarsh - Product Owner will be having a chat with Haris - Scrum Master to discuss the risk management plan.

If Akarsh doesn't approve the risk management plan, modifications by Haris and DEVs will be made.

Another meeting will be held between Akarsh and Haris, once Akarsh approves, we can move forward (or the cycle of modifying the risk plan repeats).

