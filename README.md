# SIEM Home Lab

> **Work in progress.** This is a build log. Steps are ticked off and findings are written up only after I have actually done them.

## Goal

Build a small, safe lab to practise the SOC workflow end to end: collect logs, generate suspicious activity, see it in a SIEM, and triage it.

## Planned architecture

- One SIEM/manager VM, using the free open-source Wazuh platform (https://documentation.wazuh.com/)
- One Windows endpoint and one Linux endpoint with the agent installed
- An isolated lab network, so nothing touches real systems

## Roadmap

- [ ] Set up the SIEM VM following the official quickstart
- [ ] Enrol a Windows and a Linux agent
- [ ] Confirm logs are arriving
- [ ] Simulate failed SSH logins and write up the alerts
- [ ] Simulate an encoded PowerShell command and trace the alert
- [ ] Write a short incident report for one alert

## Findings

_Nothing recorded yet. Each finished step gets its own entry in docs/build-log.md, with screenshots._

## Notes

Lab only. Do not run attack simulations outside an isolated environment you own.

## License

MIT
