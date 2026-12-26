# IT Automation Toolkit

**Portfolio case study and independent examples.** No production scripts are published here.

## Professional experience

Implemented 30+ workflows, applications and scripts through Power Automate, Power Apps, Python and PowerShell to reduce manual work, connect business applications and streamline IT administration.

## Automation design principles

- Document the process, owner and expected result before implementation.
- Validate inputs and make recurring operations idempotent.
- Use explicit permissions, managed credentials and secure secret storage.
- Include failure handling, structured logs and a human escalation route.
- Measure operational value through completion rate, exception count and manual effort avoided.

## Example: read-only inventory report

A small standalone Python example using fictional devices. This does not connect to any service or change any system.

```python
from collections import Counter

devices = [
    {"id": "demo-01", "status": "compliant"},
    {"id": "demo-02", "status": "review"},
    {"id": "demo-03", "status": "compliant"},
]
counts = Counter(device["status"] for device in devices)
assert counts["compliant"] == 2
print(dict(counts))
```

## Example: read-only PowerShell reporting

```powershell
$Devices = @(
    [PSCustomObject]@{ Id = 'demo-01'; Status = 'Compliant' }
    [PSCustomObject]@{ Id = 'demo-02'; Status = 'Review' }
)
$Devices | Group-Object Status | Select-Object Name, Count
```

## Typical workflow lifecycle

Intake → Validation → Approval when necessary → Execution → Logging → Monitoring and improvement.

**Technologies:** Power Automate, Power Apps, Python, PowerShell, Microsoft 365, REST APIs.

[Professional profile](https://github.com/Aliben02)
