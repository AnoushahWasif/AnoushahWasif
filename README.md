### Hi, I'm Anoushah

Software engineer working toward AI for application security: using ML and LLMs to find, rank and explain security risks in software.

**See my portfolio: [anoushahwasif.github.io](https://anoushahwasif.github.io/)**

[![My portfolio: security tools for AI and software](https://anoushahwasif.github.io/img/share.png)](https://anoushahwasif.github.io/)

## Projects

### In progress

- [agent-firewall](https://github.com/AnoushahWasif/agent-firewall): sits between an AI agent and its tools and stops secrets leaking. All 24 final-test attacks leaked data without it, none with it. Next: a run with a real local model.
- [dns-server-python](https://github.com/AnoushahWasif/dns-server-python): a DNS server written from the raw bytes up, now a security sensor for a home network. Next: a trial on a real one.
- [mcp-security-scanner](https://github.com/AnoushahWasif/mcp-security-scanner): checks MCP servers for poisoned tools, with an open benchmark of 1,225 labelled examples ([try it](https://anoushahwasif.github.io/mcp-security-scanner/)). In a blind test it caught 145 of 178 published attacks it had never seen, and wrongly flagged 8 of 1,270 tools and other definitions from popular servers. Next: reading more kinds of server code.
- [access-review](https://github.com/AnoushahWasif/access-review): asks managers who should still have access, then checks that removed access is really gone. Reviewers get email reminders. Next: a second Admin to approve sensitive actions.
- [threatlens](https://github.com/AnoushahWasif/threatlens): ranks a project's vulnerable dependencies by real risk and drafts threat models. Next: the AWS deploy.
- [home-security-lab](https://github.com/AnoushahWasif/home-security-lab): turns attacks on an SSH honeypot into incidents tagged with MITRE ATT&CK. Next: putting the honeypot online.
- [islamabad-open-world](https://github.com/AnoushahWasif/islamabad-open-world): a driving game in a stylised Islamabad, built from real map data ([play it](https://anoushahwasif.github.io/islamabad-open-world/)). Next: a check on a real phone.
- [csslp-notes](https://github.com/AnoushahWasif/csslp-notes): my study notes for the CSSLP secure software exam.

### Finished

**Security**
- [prompt-injection-guard](https://github.com/AnoushahWasif/prompt-injection-guard): flags prompt injection before it reaches an LLM. Catches 97.4% at 0.8% false alarms on text like its training data.
- [vuln-triage](https://github.com/AnoushahWasif/vuln-triage): ranks the vulnerabilities in a lockfile or SBOM by what to fix first.
- [aws-misconfig-auditor](https://github.com/AnoushahWasif/aws-misconfig-auditor): finds risky AWS settings with 17 fixed rules, explained by a local LLM.
- [network-intrusion-detection](https://github.com/AnoushahWasif/network-intrusion-detection): caught 91.1% of attacks on the official UNSW-NB15 test at 4.7% false alarms.
- [phishing-url-detector](https://github.com/AnoushahWasif/phishing-url-detector): spots phishing links from the URL alone, with an API and a Chrome extension.
- [secure-fastapi-template](https://github.com/AnoushahWasif/secure-fastapi-template): a FastAPI starter with its security checks already working.

**Machine learning**
- [log-anomaly-detection](https://github.com/AnoushahWasif/log-anomaly-detection): finds failing jobs in 11.2 million log lines, catching 99.3% of failures at 20 alerts per 1,000 jobs. Also ranks unusual sessions in AWS CloudTrail logs for review.
- [fraud-detection-pipeline](https://github.com/AnoushahWasif/fraud-detection-pipeline): catches 37 of 52 card frauds at about 1 alert per 1,000 transactions.
- [review-sentiment-insights](https://github.com/AnoushahWasif/review-sentiment-insights): 93.2% accuracy on 400,000 Amazon reviews, plus what unhappy customers complain about.
- [nba-match-predictor](https://github.com/AnoushahWasif/nba-match-predictor): picks 64.9% of 3,690 NBA games using only what was known before tip-off.
- [demand-forecasting](https://github.com/AnoushahWasif/demand-forecasting): daily demand for 100 products, two weeks ahead.
- [customer-churn-prediction](https://github.com/AnoushahWasif/customer-churn-prediction): catches 335 of 374 telecom customers about to leave.

**Apps and tools**
- [two-pots](https://github.com/AnoushahWasif/two-pots): splits one bank account into two pots, on phone and laptop ([demo](https://anoushahwasif.github.io/two-pots/?demo)).
- [video-auto-editor](https://github.com/AnoushahWasif/video-auto-editor): cuts silences and filler words from long recordings, on your own laptop.
- [text-to-print](https://github.com/AnoushahWasif/text-to-print): describe an object and get a 3D model checked for printing.

What's left on each project is in its Issues tab.

**Stack**
- ML: Python, pandas, scikit-learn, Jupyter
- Backend: FastAPI, .NET (C#, ASP.NET Core Web API), Node.js/Express, Flask
- Frontend: Next.js, React, TypeScript, Tailwind
- Cloud and security: AWS, Terraform, GitHub Actions, Semgrep, Trivy, Gitleaks

**Elsewhere:** [LinkedIn](https://linkedin.com/in/anoushah-wasif-42395b1b8) · [Kaggle](https://kaggle.com/anoushah)
