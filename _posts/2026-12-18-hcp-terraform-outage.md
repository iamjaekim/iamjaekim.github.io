---
layout: post
title: "HCP Terraform Went Down. Could You Still Change Production?"
description: "The December 2026 HCP Terraform outage exposed a gap in infrastructure recovery plans. A spare runner is not enough if state, credentials, and approvals still depend on the same service."
date: 2026-12-18T09:00:00-05:00
author: jaewookkim
tags:
 - terraform
 - infrastructure-as-code
 - platform-engineering
 - infrastructure
 - hashicorp
keywords:
 - HCP Terraform outage
 - Terraform Cloud outage
 - Terraform state
 - infrastructure recovery
 - degraded operating mode
comments: true
---

Hello, Jae Wook Kim here.

Your production load balancer is healthy. Then a bad routing change sends traffic to the wrong backend.

You know what to change. You can open the pull request. Someone can review it. But the workspace that normally plans and applies the change is unavailable.

You have the fix. You just don't have a safe way to apply it.

That's the question I kept coming back to after the December HCP Terraform outage. In my [post about the GitHub outage]({% link _posts/2026-08-25-github-degraded-operating-mode.md %}), I argued that most teams don't need a second GitHub. They need a way to do the few things that can't wait.

The Terraform version of that question is harder than it first sounds. Having the code and a runner doesn't mean you can safely make the change.

---

## What Actually Went Down

On December 9, HashiCorp announced that it had suspended HCP Terraform, formerly Terraform Cloud, as part of its response to a security incident. On December 15 UTC, it announced that service had been fully restored, with auto-apply turned off so customers could decide when to re-enable it.

The distinction in [HashiCorp's December 17 update](https://discuss.hashicorp.com/raw/78844) matters. Malicious activity in its internal CI systems exposed internal automation credentials. During the investigation, HashiCorp also identified potential misuse of API tokens in a small subset of HCP Terraform customer organizations. It initially couldn't rule out a connection between the two. Its investigation found no evidence that customer data was accessed through a compromise of the HCP Terraform platform or its cryptographic systems.

In other words, HCP Terraform was suspended. That doesn't mean the Terraform CLI stopped working or that published Terraform releases were compromised. HashiCorp said it verified its published releases as authentic.

---

## A Spare Runner Is Not a Recovery Plan

Say your fallback is to run Terraform from GitHub Actions or an engineer's laptop.

Where does that execution get the current state? How does it get cloud credentials? Who can tell whether the last run finished, failed halfway through, or is still in flight?

If the answers are all "HCP Terraform," you've changed where the command runs. You haven't removed the dependency.

| What you need | What the fallback has to prove |
|---|---|
| State | It can reliably access authoritative state. A snapshot from yesterday isn't enough. |
| Credentials | A named responder can get short-lived, scoped access without the unavailable service. |
| Coordination | The normal and emergency paths can't both write to the same resources. |
| Approval and audit | Someone can approve the action, and the record survives outside the unavailable service. |

The state row is where I'd start. If the authoritative state is unavailable, I wouldn't point Terraform at an old copy and hope the plan looks right. A failed apply can leave real changes behind. And if the normal runner comes back while the emergency runner is active, you now have two paths trying to manage the same resources.

This is also why switching to OpenTofu isn't an answer to this particular problem. Changing the binary doesn't, by itself, give you independent access to state, credentials, or approvals.

---

## Make the Emergency Path Smaller Than Terraform

Go back to the bad routing change. Do you need a general-purpose Terraform runner to recover, or do you need a named responder to restore one known-good routing target?

I'd start with the second option. If the platform supports it, use an approved, narrowly scoped cloud operation with short-lived access. Record what changed and why. If Terraform owns that setting, make the drift explicit and hold normal applies for that workspace until someone has checked the next plan.

That last part matters. Suppose the emergency action sends traffic back to the healthy backend, but the configuration in Git still points to the broken one. The next apply could undo the recovery.

**The emergency action restores service. Reconciliation keeps the next apply from breaking it again.**

And if you can't safely make the change without Terraform, a change freeze can be the right answer. Write down which workspaces can wait and which operations can't. Don't leave that decision to whoever happens to be on call.

---

## Test One Change Without HCP Terraform

Pick a non-production service and give the on-call engineer one job: restore the last known-good traffic target without opening HCP Terraform.

1. Find the runbook and confirm the previous target.
2. Get time-limited access and independent approval.
3. Make the change, verify traffic, and record what happened.
4. Bring the normal path back and review a fresh plan before resuming applies.

If the runbook says "check the last HCP Terraform run" and there's no other way to get that information, the drill worked. You found the dependency before you needed it.

---

## The Takeaway

I wouldn't move every workspace or build a second IaC platform because of one outage. I'd pick the production operations that can't wait, give each one a narrow recovery path, and test that path with the normal service unavailable.

**Don't ask whether you can run Terraform somewhere else. Ask whether you can make one safe production change and prove what happened afterward.**
