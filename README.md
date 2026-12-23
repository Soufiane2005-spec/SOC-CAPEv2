# SOC-CAPEv2
## Creation of a Security Operations Center (SOC) with a CAPEv2 Sandbox

### Project objective
Build a local cybersecurity lab integrating:
- CAPEv2 for automated malware analysis.
- A SOC monitoring infrastructure for log collection, detection and alerting.
- An integration mechanism to transfer sanitized analysis results from CAPEv2 to the SOC.

### Constraints
- Local infrastructure only.
- No cloud services.
- No containerization.
- Two-person team.

### Project structure
- soc/: SOC infrastructure and monitoring.
- capev2/: CAPEv2 sandbox.
- integration/: communication between CAPEv2 and SOC.
- docs/: technical documentation and final report.
- screenshots/: project evidence.

### Security
All experiments must be performed in an isolated lab using safe or authorized test files.
Never commit malware samples, credentials, private keys or sensitive data.
