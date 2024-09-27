# Identify Risks
## Technical Risks
* **System Breakage:** In our feature implementation, we run the risk of introducing new bugs and errors that negatively impact the game 

## Operational Risks
* **Resource Usage:** Our new features could cause an added strain on computer resources and cause for gameplay that freezes or is outside of the capacity of the computer 
* **Third-Party Dependencies:** Incorporation of third-party libraries in our game could introduce vulnerabilities

## Client Risks
* **End-User Satisfaction:** Our new features could be too difficult or changes that the end-user does not appreciate, and we could make the game worse in terms of user-satisfaction 

# Analyze Risks
|Risk|Likelihood|Impact|Description|
|----|----------|------|-----------|
|System Breakage|Medium|High|New bugs and errors can lead to significant user frustration|
|Resource Usage|Low|Medium|Upgrading computer specs might be required if the game becomes large enough|
|Third-Party Risks|Low|High|Vulnerabilities in the game could be used by malicious parties to steal data|
|End-User Satisfaction|Low|Medium|New features could lead to a decrease in customer satisfaction|

# Evaluate and Prioritize Risks
1. **System Breakage** – Medium likelihood, high impact 
2. **Third-Party Risks** – Low likelihood, high impact 
3. **End-User Satisfaction** – Low likelihood, medium impact 
4. **Resource Usage** – Low likelihood, medium impact

# Plan Risk Mitigation
## System Breakage
We should extensively test the new features being added to discover hidden bugs, or errors prior to pushing changes to final production. We should also use Jira to track any issues we find in our testing, as well as separate branches for each development task to ensure separation of code with potential issues. 

## Third-Party Risks
Ensure that any third-party libraries we are adding have no vulnerabilities we should be concerned about. We can use vulnerability assessments of the libraries to ensure that we are incorporating safe code into our game. 

## End-User Satisfaction
Complete research and get feedback on proposed development stories from the end-user to verify that new features added will benefit the user and align with the user's vision of the game. 

## Resource Usage
Review components and stay away from making large changes that could impact the resources required to run the game (eg. Making the resolution 4K). We will also complete performance testing for code changes prior to merging to our master branch to track how changes affect the required resources. 