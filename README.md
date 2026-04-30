<p align="center">
  <a href="https://skopx.com">
    <img src="https://skopx.com/logo-light.png" alt="Skopx" width="200" />
  </a>
</p>

<h1 align="center">Business Automation Templates</h1>

<p align="center">
  <strong>50+ ready-to-use automation workflow templates for every department.</strong><br/>
  Copy, customize, and deploy. Stop doing manually what AI can handle.
</p>

<p align="center">
  <a href="https://skopx.com"><img src="https://img.shields.io/badge/Skopx-Platform-6366f1?style=for-the-badge" alt="Skopx" /></a>
  <img src="https://img.shields.io/badge/Templates-50+-10b981?style=for-the-badge" alt="Templates" />
  <img src="https://img.shields.io/badge/Departments-7-f59e0b?style=for-the-badge" alt="Departments" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="MIT License" /></a>
</p>

---

## Why These Templates Exist

Automation should not require a consulting engagement. Most business workflows follow predictable patterns: something happens (trigger), an analysis runs (logic), and an action is taken (output). The hard part is not the technology. It is knowing which workflows to automate and how to structure them.

This repository contains **50+ automation templates** organized by department. Each template specifies the trigger, the action, and the tools involved. You can implement these with [Skopx](https://skopx.com), with custom scripts, or with any automation platform.

---

## Table of Contents

- [Sales Automation](#sales-automation)
- [Marketing Automation](#marketing-automation)
- [Operations](#operations)
- [HR](#hr)
- [Finance](#finance)
- [Customer Success](#customer-success)
- [IT](#it)
- [Implement These with Skopx](#implement-these-with-skopx)
- [Template Structure](#template-structure)
- [Code Examples](#code-examples)
- [About Skopx](#about-skopx)

---

## Sales Automation

| # | Template | Trigger | Action | Tools Connected |
|---|----------|---------|--------|-----------------|
| 1 | Lead qualification workflow | New lead created in CRM | AI scores lead based on firmographic data, engagement signals, and ICP fit; routes high-score leads to reps immediately | CRM, Enrichment API, Slack |
| 2 | Deal stage progression alerts | Deal moves to a new stage | Notify deal owner with next-step checklist, update forecast, and log stage duration metrics | CRM, Slack, Analytics DB |
| 3 | Win/loss analysis automation | Deal marked as Closed Won or Closed Lost | AI analyzes deal attributes (size, industry, cycle length, competitors) and generates a win/loss report | CRM, Email, Google Docs |
| 4 | Stale deal detection | Daily at 8am | Scan pipeline for deals with no activity in 14+ days; alert rep and manager with recommended actions | CRM, Slack |
| 5 | Competitive intelligence alerts | Competitor mentioned in a deal note or email | Pull latest battlecard data and surface competitive positioning tips to the rep | CRM, Intel API, Slack |
| 6 | Quote approval workflow | Quote generated above $50K threshold | Route to VP Sales for review, attach deal context and discount analysis, enforce pricing guidelines | CRM, CPQ, Slack, Email |
| 7 | Renewal pipeline builder | 120 days before contract renewal | Create renewal opportunity, pull usage analytics, calculate health score, assign to account manager | CRM, Product Analytics, CS Platform |
| 8 | Meeting prep brief | 30 minutes before a scheduled prospect call | Generate briefing doc with account history, recent news, stakeholder org chart, and suggested talking points | Calendar, CRM, News API, Email |
| 9 | Commission calculation | Deal marked as Closed Won | Calculate rep commission based on comp plan rules, apply accelerators/decelerators, update tracker | CRM, Comp Plan DB, Google Sheets |
| 10 | Territory rebalancing alert | Monthly on the 1st | Analyze territory performance metrics, identify over/under-performing territories, recommend adjustments | CRM, Analytics DB, Email |

### Sales Automation: Implementation Example

```python
# Template 1: Lead Qualification Workflow
import asyncio
from datetime import datetime

class LeadQualificationWorkflow:
    """Automatically score and route new leads."""
    
    def __init__(self, crm, enrichment_api, slack, ai_model):
        self.crm = crm
        self.enrichment = enrichment_api
        self.slack = slack
        self.ai = ai_model
    
    async def on_new_lead(self, lead_id: str):
        # Step 1: Pull lead data from CRM
        lead = await self.crm.get_lead(lead_id)
        
        # Step 2: Enrich with firmographic data
        company_data = await self.enrichment.lookup(lead["company_domain"])
        
        # Step 3: AI scoring
        score = await self.ai.score_lead({
            "lead": lead,
            "company": company_data,
            "icp_criteria": {
                "min_employees": 50,
                "target_industries": ["saas", "fintech", "healthcare"],
                "min_revenue": 5_000_000,
            },
        })
        
        # Step 4: Route based on score
        if score >= 80:
            await self.slack.send(
                channel="#high-priority-leads",
                message=f"Hot lead: {lead['name']} at {lead['company']} "
                        f"(Score: {score}/100). Respond within 1 hour.",
            )
            await self.crm.assign_lead(lead_id, priority="high")
        elif score >= 50:
            await self.crm.assign_lead(lead_id, priority="medium")
        else:
            await self.crm.add_to_nurture(lead_id, sequence="low_score")
        
        # Step 5: Log the scoring event
        await self.crm.log_activity(lead_id, {
            "type": "ai_scoring",
            "score": score,
            "timestamp": datetime.utcnow().isoformat(),
            "enrichment_data": company_data,
        })
```

---

## Marketing Automation

| # | Template | Trigger | Action | Tools Connected |
|---|----------|---------|--------|-----------------|
| 11 | Campaign performance report | Weekly on Monday at 7am | Generate a report with metrics for all active campaigns: spend, leads, CPL, conversion rate, pipeline generated | Ad Platforms, CRM, Email |
| 12 | Content calendar automation | New content piece published | Update content calendar, trigger social distribution, schedule follow-up email blast, log performance baseline | CMS, Social Tools, Email Platform, Google Sheets |
| 13 | Lead nurture sequence trigger | Lead downloads a gated asset | Enroll in segment-specific nurture sequence based on content topic, buyer stage, and lead score | Marketing Automation, CRM |
| 14 | SEO ranking monitor | Daily at 6am | Check keyword rankings for target terms, alert on significant position changes (up or down 5+), track competitors | SEO Tool, Slack, Google Sheets |
| 15 | MQL to SQL handoff | Lead reaches MQL threshold | Create task for assigned SDR, attach lead scoring breakdown and activity timeline, start SLA timer | Marketing Automation, CRM, Slack |
| 16 | Event follow-up workflow | Webinar or event concludes | Segment attendees versus no-shows, send personalized follow-up emails, create CRM tasks for hot leads | Event Platform, Email, CRM |
| 17 | Ad spend anomaly detection | Hourly during business hours | Monitor ad spend pacing versus daily budget, alert if spend rate will exceed budget by 20%+ | Ad Platforms, Slack, Finance DB |
| 18 | Competitor content tracker | Daily at 9am | Monitor competitor blogs, social accounts, and press releases for new content; summarize in a digest | Web Scraper, Slack, Google Docs |

### Marketing Automation: Implementation Example

```javascript
// Template 11: Campaign Performance Report

async function generateCampaignReport() {
  // Gather data from all platforms
  const [googleAds, linkedIn, meta, hubspot] = await Promise.all([
    fetchGoogleAdsMetrics({ dateRange: "last_7_days" }),
    fetchLinkedInAdsMetrics({ dateRange: "last_7_days" }),
    fetchMetaAdsMetrics({ dateRange: "last_7_days" }),
    fetchHubSpotPipeline({ dateRange: "last_7_days" }),
  ]);

  // Combine and calculate derived metrics
  const campaigns = mergeCampaignData(googleAds, linkedIn, meta);
  
  const report = campaigns.map(campaign => ({
    name: campaign.name,
    platform: campaign.platform,
    spend: campaign.spend,
    leads: campaign.leads,
    cpl: campaign.leads > 0 ? campaign.spend / campaign.leads : null,
    mqls: matchLeadsToPipeline(campaign.leads, hubspot),
    pipeline: calculatePipelineValue(campaign, hubspot),
    roas: campaign.revenue / campaign.spend,
  }));

  // Sort by pipeline generated (descending)
  report.sort((a, b) => b.pipeline - a.pipeline);

  // Generate summary with AI
  const summary = await generateAISummary(report, {
    focus: "top performers, underperformers, and recommended actions",
    format: "3 bullet points max",
  });

  // Send report
  await sendEmail({
    to: "marketing-team@company.com",
    subject: `Weekly Campaign Report: ${formatDate(new Date())}`,
    body: formatReportEmail(report, summary),
  });

  await postToSlack("#marketing", {
    text: `Campaign report is in. ${summary.headline}`,
    attachment: formatSlackTable(report.slice(0, 5)),
  });
}
```

---

## Operations

| # | Template | Trigger | Action | Tools Connected |
|---|----------|---------|--------|-----------------|
| 19 | Daily standup summary | Daily at 9am | Pull yesterday's completed tasks, today's planned work, and blockers for each team member; post summary | Project Management, Slack |
| 20 | Incident escalation workflow | Incident severity >= P1 | Page on-call engineer, create war room channel, pull recent deploy history, start incident timeline | PagerDuty, Slack, GitHub, Status Page |
| 21 | Capacity planning alerts | Weekly on Friday | Analyze team utilization rates, flag teams above 90% capacity, project workload for next 2 weeks | Project Management, HR System, Email |
| 22 | Process SLA monitoring | Continuous | Track process step durations against SLA targets, alert when a step exceeds 80% of its time limit | Workflow Engine, Slack, Analytics DB |
| 23 | Vendor contract renewal tracker | 90 days before contract expires | Alert procurement team, pull usage analytics for the vendor, compare to alternatives, draft renewal brief | Contract DB, Finance System, Email |
| 24 | Knowledge base freshness audit | Monthly on the 15th | Identify docs not updated in 6+ months, check for broken links, flag docs with high view count but low ratings | Wiki/CMS, Slack, Google Sheets |
| 25 | Cross-team dependency tracker | Daily at 8am | Scan project boards for blocked items with cross-team dependencies, alert both teams, track resolution time | Project Management, Slack |
| 26 | Meeting cost calculator | End of each week | Calculate total meeting hours per team, estimate cost (hours x avg hourly rate), highlight meetings with no action items | Calendar, HR System, Slack |

### Operations: Implementation Example

```python
# Template 20: Incident Escalation Workflow

class IncidentEscalation:
    """Automated P1 incident response workflow."""
    
    SEVERITY_THRESHOLDS = {
        "P1": {"response_time_min": 5, "war_room": True, "exec_notify": True},
        "P2": {"response_time_min": 30, "war_room": False, "exec_notify": False},
        "P3": {"response_time_min": 120, "war_room": False, "exec_notify": False},
    }
    
    async def handle_incident(self, incident: dict):
        severity = incident["severity"]
        config = self.SEVERITY_THRESHOLDS[severity]
        
        # 1. Page on-call engineer
        oncall = await self.pagerduty.get_oncall(incident["service"])
        await self.pagerduty.create_incident(
            assignee=oncall,
            title=incident["title"],
            urgency="high" if severity == "P1" else "low",
        )
        
        # 2. Create war room if needed
        if config["war_room"]:
            channel = await self.slack.create_channel(
                name=f"inc-{incident['id']}-{incident['title'][:20]}",
                topic=f"P1 Incident: {incident['title']}",
            )
            
            # Post initial context
            recent_deploys = await self.github.get_recent_deploys(
                service=incident["service"],
                hours=4,
            )
            
            await self.slack.post(channel, {
                "text": (
                    f"Incident: {incident['title']}\n"
                    f"Service: {incident['service']}\n"
                    f"Detected: {incident['detected_at']}\n"
                    f"On-call: @{oncall['name']}\n\n"
                    f"Recent deploys (last 4h):\n"
                    + "\n".join(
                        f"  {d['sha'][:8]} by {d['author']} at {d['time']}"
                        for d in recent_deploys
                    )
                ),
            })
        
        # 3. Notify executives for P1
        if config["exec_notify"]:
            await self.slack.post("#exec-alerts", {
                "text": (
                    f"P1 Incident declared: {incident['title']}. "
                    f"War room: #{channel['name']}. "
                    f"On-call: {oncall['name']}."
                ),
            })
        
        # 4. Start status page update
        await self.statuspage.create_incident(
            title=incident["title"],
            status="investigating",
            components=[incident["service"]],
        )
```

---

## HR

| # | Template | Trigger | Action | Tools Connected |
|---|----------|---------|--------|-----------------|
| 27 | Onboarding checklist automation | New hire start date minus 7 days | Generate personalized onboarding plan, provision accounts, schedule orientation meetings, assign buddy | HRIS, IT Provisioning, Calendar, Slack |
| 28 | Time-off approval workflow | PTO request submitted | Check team coverage, verify remaining balance, route to manager with coverage analysis, auto-approve if policy allows | HRIS, Calendar, Slack |
| 29 | Performance review reminders | Review cycle start date | Send reminders to managers and reports at key milestones (self-review due, peer reviews due, calibration date) | HRIS, Email, Calendar |
| 30 | Employee anniversary recognition | Employee work anniversary | Post celebration message in team channel, remind manager to schedule check-in, generate tenure milestone badge | HRIS, Slack, Email |
| 31 | Offboarding workflow | Termination date entered | Trigger access revocation checklist, schedule exit interview, initiate equipment return, update org chart | HRIS, IT Systems, Calendar, Email |
| 32 | Hiring pipeline weekly digest | Weekly on Monday at 8am | Summarize open roles, candidates per stage, time-in-stage metrics, interviews scheduled this week, offer acceptance rate | ATS, Email, Google Sheets |

### HR: Implementation Example

```python
# Template 27: Onboarding Checklist Automation

async def create_onboarding_plan(new_hire: dict):
    """Generate and execute a personalized onboarding plan."""
    
    department = new_hire["department"]
    role = new_hire["role"]
    start_date = new_hire["start_date"]
    manager = await hris.get_manager(new_hire["manager_id"])
    
    # 1. IT Provisioning
    accounts = determine_required_accounts(department, role)
    for account in accounts:
        await it_provisioning.create_account(
            user=new_hire["email"],
            service=account["service"],
            role=account["access_level"],
        )
    
    # 2. Schedule orientation meetings
    orientation_meetings = [
        {"title": "Welcome with Manager", "with": manager["email"],
         "day": 1, "duration_min": 60},
        {"title": "IT Setup and Tools Walkthrough", "with": "it-support@company.com",
         "day": 1, "duration_min": 30},
        {"title": "HR Benefits Overview", "with": "hr@company.com",
         "day": 1, "duration_min": 45},
        {"title": "Team Introduction", "with": f"{department}-team@company.com",
         "day": 2, "duration_min": 30},
        {"title": "Product Deep Dive", "with": "product@company.com",
         "day": 3, "duration_min": 60},
        {"title": "30-Day Goals Setting", "with": manager["email"],
         "day": 5, "duration_min": 60},
    ]
    
    for meeting in orientation_meetings:
        meeting_date = add_business_days(start_date, meeting["day"] - 1)
        await calendar.schedule(
            title=meeting["title"],
            attendees=[new_hire["email"], meeting["with"]],
            date=meeting_date,
            duration=meeting["duration_min"],
        )
    
    # 3. Assign onboarding buddy
    buddy = await hris.find_buddy(
        department=department,
        exclude=[new_hire["id"], manager["id"]],
        tenure_min_months=6,
    )
    
    await slack.send_dm(buddy["slack_id"], {
        "text": (
            f"You have been selected as the onboarding buddy for "
            f"{new_hire['name']}, starting {start_date}. "
            f"Please reach out to welcome them on their first day."
        ),
    })
    
    # 4. Create Slack channel
    await slack.create_channel(
        name=f"onboarding-{new_hire['name'].lower().replace(' ', '-')}",
        members=[new_hire["email"], manager["email"], buddy["email"]],
        topic=f"Onboarding hub for {new_hire['name']}",
    )
    
    return {
        "accounts_provisioned": len(accounts),
        "meetings_scheduled": len(orientation_meetings),
        "buddy_assigned": buddy["name"],
    }
```

---

## Finance

| # | Template | Trigger | Action | Tools Connected |
|---|----------|---------|--------|-----------------|
| 33 | Expense report automation | Expense submitted via app or email | OCR receipt, categorize expense, check against policy, route for approval or flag violations | Expense System, OCR API, Slack |
| 34 | Invoice tracking and matching | Invoice received via email | Extract invoice data, match to purchase order, flag discrepancies, route for approval if matched | Email, AP System, ERP |
| 35 | Budget variance alerts | Monthly after close | Compare actuals to budget by department and line item, generate variance report, alert on items exceeding 10% variance | ERP, Google Sheets, Email |
| 36 | Revenue recognition automation | Contract signed or milestone reached | Apply ASC 606 rules, calculate recognizable revenue, generate journal entries, flag exceptions | CRM, ERP, Accounting System |
| 37 | Cash flow forecast update | Daily at 7am | Pull AR aging, AP schedule, and recurring expenses; project cash position for next 30/60/90 days | Banking API, ERP, Google Sheets |
| 38 | Vendor payment reminders | 7 days before payment due date | Notify AP team of upcoming payments, verify approval status, prepare payment batch | AP System, Banking, Slack |

### Finance: Implementation Example

```javascript
// Template 33: Expense Report Automation

async function processExpenseSubmission(submission) {
  const results = {
    receipts_processed: 0,
    policy_violations: [],
    total_amount: 0,
    approval_routed: false,
  };

  for (const receipt of submission.receipts) {
    // 1. OCR the receipt
    const extracted = await ocrService.extract(receipt.imageUrl);
    
    // 2. Categorize the expense
    const category = await aiCategorize(extracted.description, {
      categories: [
        "travel", "meals", "software", "office_supplies",
        "equipment", "professional_services", "other",
      ],
    });

    // 3. Policy check
    const violations = checkPolicy(extracted, category, {
      maxMealPerPerson: 75,
      maxSoftwareMonthly: 500,
      requiresPreApproval: ["equipment", "professional_services"],
      blockedCategories: [],
    });

    if (violations.length > 0) {
      results.policy_violations.push(...violations);
    }

    results.receipts_processed++;
    results.total_amount += extracted.amount;
  }

  // 4. Route for approval
  if (results.policy_violations.length === 0) {
    const approver = await getApprover(
      submission.submitter,
      results.total_amount
    );
    
    await sendApprovalRequest(approver, {
      submitter: submission.submitter,
      amount: results.total_amount,
      receipts: results.receipts_processed,
      category_breakdown: submission.receipts.map(r => r.category),
    });
    
    results.approval_routed = true;
  } else {
    // Flag for manual review
    await slack.post("#finance-reviews", {
      text: `Expense submission from ${submission.submitter.name} `
        + `($${results.total_amount.toFixed(2)}) has `
        + `${results.policy_violations.length} policy violation(s). `
        + `Review required.`,
    });
  }

  return results;
}
```

---

## Customer Success

| # | Template | Trigger | Action | Tools Connected |
|---|----------|---------|--------|-----------------|
| 39 | Churn risk alerts | Health score drops below threshold | Alert CSM with risk factors, pull usage trends, suggest intervention playbook, create task in CS platform | CS Platform, Product Analytics, Slack |
| 40 | QBR preparation workflow | 14 days before scheduled QBR | Generate QBR deck with usage metrics, ROI calculations, support history, and renewal discussion points | CS Platform, CRM, Product Analytics, Google Slides |
| 41 | NPS follow-up automation | NPS survey response received | Route detractors to CSM for immediate follow-up, route promoters to advocacy program, log all responses | Survey Tool, CRM, CS Platform, Slack |
| 42 | Usage milestone celebration | Customer reaches a usage milestone | Send congratulations message, share best practices for next level, notify CSM of expansion opportunity | Product Analytics, Email, CRM |
| 43 | Support escalation to CS | Support ticket reopened 3+ times | Alert assigned CSM, attach full ticket history, create action plan task, schedule customer call | Support Platform, CS Platform, Calendar, Slack |
| 44 | Onboarding progress tracker | Customer starts onboarding | Track completion of onboarding steps, send reminders for incomplete steps, alert CSM if customer stalls for 7+ days | CS Platform, Product Analytics, Email, Slack |

### Customer Success: Implementation Example

```python
# Template 39: Churn Risk Alert Workflow

class ChurnRiskMonitor:
    """Monitor customer health and alert on churn risk."""
    
    RISK_THRESHOLDS = {
        "critical": 30,   # Health score below 30
        "high": 50,       # Health score below 50
        "medium": 70,     # Health score below 70
    }
    
    async def daily_scan(self):
        """Run daily churn risk scan across all accounts."""
        accounts = await self.cs_platform.get_all_accounts()
        
        for account in accounts:
            health = await self.calculate_health_score(account)
            previous = await self.get_previous_score(account["id"])
            
            # Alert on score drop
            if health["score"] < previous["score"] - 10:
                await self.trigger_alert(account, health, previous)
    
    async def calculate_health_score(self, account: dict) -> dict:
        # Pull signals from multiple sources
        usage = await self.analytics.get_usage_trend(
            account["id"], days=30
        )
        support = await self.support.get_ticket_summary(
            account["id"], days=30
        )
        engagement = await self.crm.get_engagement_score(account["id"])
        
        # Weighted health score
        score = (
            usage["trend_score"] * 0.4 +
            support["satisfaction_score"] * 0.3 +
            engagement["score"] * 0.3
        )
        
        risk_factors = []
        if usage["logins_trend"] == "declining":
            risk_factors.append("Login frequency declining")
        if support["open_tickets"] > 5:
            risk_factors.append(f"{support['open_tickets']} open support tickets")
        if engagement["days_since_last_meeting"] > 60:
            risk_factors.append("No CSM meeting in 60+ days")
        
        return {
            "score": round(score),
            "risk_factors": risk_factors,
            "usage": usage,
            "support": support,
        }
    
    async def trigger_alert(self, account, health, previous):
        severity = "critical" if health["score"] < 30 else "high"
        csm = await self.cs_platform.get_csm(account["id"])
        
        await self.slack.send_dm(csm["slack_id"], {
            "text": (
                f"Churn risk alert for {account['name']}.\n"
                f"Health score dropped from {previous['score']} "
                f"to {health['score']}.\n\n"
                f"Risk factors:\n"
                + "\n".join(f"  - {f}" for f in health["risk_factors"])
                + f"\n\nContract value: ${account['arr']:,.0f}"
                + f"\nRenewal date: {account['renewal_date']}"
            ),
        })
        
        # Create intervention task
        await self.cs_platform.create_task(
            account_id=account["id"],
            assignee=csm["id"],
            title=f"Churn risk intervention: {account['name']}",
            priority=severity,
            due_days=3,
        )
```

---

## IT

| # | Template | Trigger | Action | Tools Connected |
|---|----------|---------|--------|-----------------|
| 45 | System health monitoring | Every 5 minutes | Check uptime, response times, error rates, and resource utilization across all services; alert on anomalies | Monitoring Tools, Slack, Status Page |
| 46 | Security alert triage | Security alert from SIEM | AI classifies threat severity and type, enriches with threat intel, routes critical alerts to security team, auto-resolves known false positives | SIEM, Threat Intel API, Slack, Ticketing |
| 47 | License renewal tracking | 60 days before license expires | Notify IT procurement, pull usage analytics for the tool, compare to alternatives and pricing, generate renewal brief | License DB, Usage Analytics, Email |
| 48 | Access review automation | Quarterly | Pull all user access across systems, flag excessive permissions, identify dormant accounts, generate access review report for managers | IAM, HRIS, Email, Compliance DB |
| 49 | Backup verification | Daily at 2am | Verify backup completion for all critical systems, check backup integrity, alert on failures, track backup size trends | Backup Tools, Monitoring, Slack |
| 50 | Change management tracking | Change request submitted | Route through CAB approval workflow, check for conflicting changes, schedule maintenance window, notify affected teams | ITSM, Calendar, Slack, Email |

### IT: Implementation Example

```javascript
// Template 46: Security Alert Triage

async function triageSecurityAlert(alert) {
  // 1. Enrich with threat intelligence
  const enrichment = await threatIntel.lookup({
    indicators: alert.indicators,  // IPs, domains, hashes
    sources: ["virustotal", "abuseipdb", "mitre"],
  });

  // 2. AI classification
  const classification = await aiClassify(alert, enrichment, {
    categories: [
      "malware", "phishing", "brute_force", "data_exfiltration",
      "insider_threat", "misconfiguration", "false_positive",
    ],
    severity_levels: ["critical", "high", "medium", "low", "info"],
  });

  // 3. Check against known false positive patterns
  const knownFP = await falsePositiveDB.match(alert);
  if (knownFP) {
    await siem.resolve(alert.id, {
      reason: "known_false_positive",
      pattern: knownFP.pattern_id,
    });
    await logTriage(alert, "auto_resolved", knownFP);
    return { action: "auto_resolved" };
  }

  // 4. Route based on severity
  if (classification.severity === "critical") {
    // Page security team immediately
    await pagerduty.page({
      service: "security-oncall",
      title: `CRITICAL: ${classification.category} detected`,
      details: formatAlertDetails(alert, enrichment, classification),
    });
    
    // Create war room
    await slack.createChannel({
      name: `sec-${alert.id}`,
      topic: `Security incident: ${classification.category}`,
    });

    // Auto-contain if enabled
    if (classification.category === "data_exfiltration") {
      await firewall.blockIP(alert.source_ip, { duration: "1h" });
    }
  } else if (classification.severity === "high") {
    await slack.post("#security-alerts", {
      text: formatAlertSummary(alert, classification),
    });
    await ticketing.create({
      title: `[${classification.severity}] ${classification.category}`,
      assignee: "security-team",
      priority: "high",
      description: formatAlertDetails(alert, enrichment, classification),
    });
  } else {
    // Medium/low: log and create ticket
    await ticketing.create({
      title: `[${classification.severity}] ${classification.category}`,
      assignee: "security-team",
      priority: classification.severity,
    });
  }

  return { action: "routed", classification };
}
```

---

## Implement These with Skopx

[Skopx](https://skopx.com) makes implementing these automation templates straightforward. Instead of wiring together multiple tools and writing custom integration code, you can set up workflows in minutes.

### How It Works

1. **Connect your tools.** Skopx integrates with 50+ data sources out of the box: CRMs, databases, project management tools, and more. [See integrations](https://skopx.com/integrations).

2. **Define your triggers.** Use Skopx's Insights Engine to set conditions: "Alert me when any deal has no activity for 14+ days" or "Notify the team when health score drops below 50."

3. **Let AI handle the logic.** Skopx's AI analyzes your data in real-time, scores risks, identifies patterns, and generates recommendations without you writing a single query.

4. **Route actions automatically.** Send alerts to Slack, generate reports in email, create tasks in your project management tool, all from a single platform.

### Example: Setting Up a Churn Risk Alert in Skopx

```
You: "Alert my CS team in Slack whenever a customer's usage drops
      more than 30% week over week. Include the account name,
      contract value, renewal date, and top 3 risk factors."

Skopx: Done. I have created a monitoring rule that:
       - Checks usage metrics daily for all active accounts
       - Compares weekly usage trends
       - Alerts #cs-alerts in Slack when usage drops exceed 30%
       - Includes account details, contract value, and risk analysis
```

That is it. No code, no complex configuration. Just describe what you want in plain English.

Learn more at [skopx.com/features](https://skopx.com/features).

---

## Template Structure

Every template in this repository follows a consistent structure so you can adapt it to any automation platform:

```yaml
name: "Template Name"
department: "Sales | Marketing | Operations | HR | Finance | CS | IT"
trigger:
  type: "event | schedule | threshold | manual"
  source: "The system that fires the trigger"
  condition: "When exactly the trigger fires"
action:
  steps:
    - description: "What happens first"
      tool: "Which tool is called"
    - description: "What happens next"
      tool: "Which tool is called"
output:
  - type: "notification | report | task | record_update"
    destination: "Where the output goes"
tools_required:
  - name: "Tool name"
    purpose: "Why it is needed"
estimated_setup_time: "Hours to implement"
estimated_time_saved: "Hours saved per week/month"
```

---

## About Skopx

[Skopx](https://skopx.com) is the AI-native business intelligence platform that turns your data into automated workflows and actionable insights. Connect your tools, describe what you need, and let AI do the rest.

- **Platform Overview**: [skopx.com](https://skopx.com)
- **Features**: [skopx.com/features](https://skopx.com/features)
- **Integrations**: [skopx.com/integrations](https://skopx.com/integrations)
- **Documentation**: [skopx.com/docs](https://skopx.com/docs)
- **Blog & Resources**: [skopx.com/resources](https://skopx.com/resources)
- **Pricing**: [skopx.com/pricing](https://skopx.com/pricing)
- **Security**: [skopx.com/security](https://skopx.com/security)
- **Book a Demo**: [skopx.com/demo](https://skopx.com/demo)

---

## Contributing

Have an automation template that works well for your team? Contributions are welcome.

1. Fork this repository
2. Add your template to the appropriate department section
3. Include trigger, action, and tools connected
4. Add a code example if possible
5. Submit a pull request

---

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

<p align="center">
  Built with care by <a href="https://skopx.com">Skopx</a>
</p>
