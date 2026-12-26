---
name: investigate-incident
description:
  Investigates an incident or delivers a requested recovery check, post-mortem
  or follow-up issue. People take all production actions.
---

# Incident response

Preserve evidence from available error, deployment, log and metric connections
before proposing action. Test explanations against current timing and symptoms.
Report impact, status, verified facts, likely cause, confidence, gaps and next
step. When appropriate propose a runbook a person can execute, including the
exact GitHub Actions file, ref and inputs. Take no production action.

Reuse existing evidence. Handle only the requested follow-up, even when a person
starts with a recovery check, post-mortem or follow-up issue.

- For recovery, verify the symptom stopped and the remediation was applied over
  the relevant window. Report resolved, open or undetermined with evidence. Say
  when another observation is needed.
- For a post-mortem, record timeline, impact, detection, established cause,
  remediation, recovery proof, accuracy of the first diagnosis and lessons. Save
  verified lessons to permitted repository memory with supporting evidence.
  Separate completed remediation from open preventive work. Give each follow-up
  an action, priority, owner, tracking link and verifiable completion condition.
  Identify missing owners and links.
- For larger work open one issue stating the problem, intended outcome,
  constraints and evidence. A person can request a spec or implementation there.
