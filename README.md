# PrintFoundry timer

This repository sends a daily wake-up request at 09:17 UTC. It uses a standard GitHub-hosted Linux runner with no checkout, third-party actions, artifacts or repository permissions. All processing and data stay on the site. The workflow only receives a progress signal.

A manual dispatch resumes the same UTC day. The service rejects duplicates after completion. The timer stops sending requests on February 1, 2027 unless the hosting budget is reviewed. Disable the workflow under Actions to stop earlier.
