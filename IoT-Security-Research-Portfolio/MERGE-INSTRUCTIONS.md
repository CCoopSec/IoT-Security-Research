# Merge and review instructions

This is a new documentation package, not a verified checkout of your Git repository. Do not delete or overwrite the original findings or Tools directory before reviewing these replacements. Copy the new Findings, Hypotheses and Research files into your local repository; merge the proposed README with your existing content.

The package contains all twelve revised research records. It deliberately excludes the original screenshots, raw credentials, actionable production abuse instructions and raw captures. No new tests were performed. Add vetted figures and private evidence references yourself.

Suggested migration map:
- ImproperCertValidation → CEB-001
- ImproperFileUpload → CEB-002 and CEB-003
- IDOR_APIReplay → CEB-004 and CEB-H01
- RaceConditionStreamHijack → CEB-005
- RFSignalExploit → CEB-006
- FaultInjection → MIC-001 and MIC-002
- FirmwareExtraction → MIC-003 and MIC-004
- New hypothesis → CEB-H02

Before deleting redundant Markdown, preserve originals privately and review existing Git history for exposed secrets. Keep original tools and unrelated content intact. Review status and attribution against the source records before public release; a draft package is not an advisory or CVE assignment.
