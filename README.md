# CodeAlpha Jenkins Remoting Project

## Project Overview
This project demonstrates Jenkins Remoting by configuring one Jenkins Controller and two remote build agents on Windows 11.

The remote agents execute Jenkins jobs independently using WebSocket communication.

## Objectives
- Configure Jenkins Controller.
- Connect two remote Jenkins agents.
- Execute jobs on Agent-1 and Agent-2.
- Verify remote execution through Jenkins Console Output.

## Technologies Used
- Jenkins
- Java 21 (Eclipse Temurin)
- Windows 11
- Jenkins Remoting
- WebSocket
- GitHub

## System Architecture

**Jenkins Controller**
- Manages jobs and agents.
- Assigns jobs based on agent labels.

**Agent-1**
- Label: `windows-agent`
- Remote Root: `C:\Jenkins\agent`

**Agent-2**
- Label: `windows-agent-2`
- Remote Root: `C:\Jenkins\agent2`

## Jenkins Jobs

| Job Name | Assigned Agent | Status |
|---|---|---|
| Remoting-Test | Agent-1 | SUCCESS |
| Remoting-Test-2 | Agent-2 | SUCCESS |

## Project Screenshots

Screenshots uploaded to this repository demonstrate:
1. Jenkins Dashboard
2. Jenkins Nodes showing online agents
3. Agent-1 successful build
4. Agent-2 successful build
5. Agent configuration

## Result
Both remote agents connected successfully to the Jenkins Controller and executed their assigned jobs.

The project demonstrates label-based job assignment and distributed build execution using Jenkins Remoting.

## Conclusion
Jenkins Remoting allows build workloads to run on remote agents instead of relying only on the controller. This improves build distribution and makes Jenkins infrastructure more scalable.
