# Recruit CRM: Product Teardown and User Stories

A self-initiated product analysis of Recruit CRM's client-feedback flow, written as user stories with acceptance criteria.

- **Author:** Anil Durgesh Yadav
- **Date:** November 2026
- **Status:** Draft for portfolio use
- **Disclaimer:** This is an independent exercise based only on public sources. I am not affiliated with Recruit CRM, and the stories are hypotheses, not claims about its roadmap.

---

## 1. Goal

- Understand how recruitment agencies share candidates with clients and collect feedback.
- Check what Recruit CRM already offers before proposing anything.
- Write user stories for the gaps that the evidence supports.

## 2. Users

- **Recruiter:** sources candidates, submits them to clients, tracks each hire.
- **Search director / team lead:** manages client projects and a team across locations.
- **Client hiring manager:** reviews shortlisted candidates and gives feedback.

## 3. What already exists (research findings)

- Recruit CRM serves 2,000+ executive search and recruitment firms across 100+ countries (per its job posting).
- The **Online Candidate Link** lets a recruiter share chosen candidates with a client. Per the [Help Centre article](https://help.recruitcrm.io/en/articles/1466788-receiving-feedback-from-clients-through-the-online-candidate-link):
  - Clients can review candidates in list or Kanban view.
  - Clients can update the hiring stages the agency allows and leave remarks.
  - The job owner and collaborators are notified of feedback or stage changes.
  - The recruiter reads remarks in the Candidate Pipeline.
- A customer, Zeren (a London executive search firm), named sharing a shortlist link with clients as a favourite feature because it saves time and shows project progress ([Zeren case study](https://recruitcrm.io/blogs/case_studies/executive-search-firm-zeren-scales-its-team/)).
- McMahon Careers valued having one integrated platform and a premium candidate portal ([McMahon Careers case study](https://recruitcrm.io/blogs/case_studies/mcmahon-careers-succeeds-with-recruit-craft/)).
- **Limits of the evidence:** the case studies are the company's own marketing, so they show the positive side only.

**Conclusion:** the basic "share a shortlist and get client feedback" flow exists. New stories must target gaps inside that flow, not the flow itself.

## 4. Where the gaps might be

- The Help Centre troubleshooting section lists two common problems:
  - A client cannot see candidate details because visibility or shared fields are not set.
  - Someone who is not the job owner or a collaborator gets no notifications.
- The article mentions only free-text remarks, not structured rejection reasons.

## 5. User stories

### US-1: Warn me before I send a link the client can't use

**Evidence:** Help Centre troubleshooting (visibility or shared fields not set).

As a recruiter, I want a warning before I share an online candidate link if candidates are hidden or key fields are not shared, so that my client never opens an empty or incomplete page.

**Acceptance criteria**
- Given no candidate on the job is visible to the client, when I click "Submit Candidates", then I see a warning with a link to set visibility.
- Given the fields shared with the client are empty or missing key details, then the warning lists what is missing.
- Given I fix the issue or choose "Send anyway", then the link is sent and the choice is logged on the job.

**Proposed success metrics** (no real data; to be measured)
- Share of sent links where the client sees candidate details on the first open.
- Number of "client cannot see candidates" support tickets.

### US-2: Let clients pick a rejection reason

**Evidence:** none yet. This is a hypothesis, because the article mentions only free-text remarks.

As a recruiter, I want clients to choose a reason when they reject a candidate on the link, so that I can spot patterns such as "salary too high" and improve my next shortlist.

**Acceptance criteria**
- Given a client moves a candidate to a rejected stage, when they save, then they choose a reason from a list my agency sets, with an optional remark.
- Given reasons are collected, when I open the job, then I see a count of rejections by reason.
- Given the agency has not made the reason compulsory, then a client who skips it can still save the stage change.

**Proposed success metrics**
- Share of rejections that carry a reason.
- Change in submissions needed per placement over time.

## 6. Priority

| Rank | Story | Why |
| --- | --- | --- |
| 1 | US-1: Pre-send warning | Backed by documented pain; small change; protects the first client impression |
| 2 | US-2: Rejection reasons | Valuable learning for recruiters, but unverified and needs agency setup |

## 7. Other ideas (unverified, may already exist)

- Reminders when a candidate sits in one stage too long.
- A weekly activity report per recruiter.
- A pipeline revenue forecast by stage.

Check each against the product before turning it into a story.

## 8. What I would do next

- Test US-2 with 3–5 recruiters and ask how they record client rejection reasons today.
- Check the product (free trial) to confirm that structured reasons do not already exist.
- Draft a one-page spec for US-1: edge cases, copy for the warning, and the metric to track.

## 9. Sources

- [Receiving feedback from clients through the Online Candidate link (Recruit CRM Help Centre)](https://help.recruitcrm.io/en/articles/1466788-receiving-feedback-from-clients-through-the-online-candidate-link)
- [How Executive Search Firm Zeren Scales its Team by 1100% (Recruit CRM case study)](https://recruitcrm.io/blogs/case_studies/executive-search-firm-zeren-scales-its-team/)
- [McMahon Careers outperformed competitors with Recruit Craft (Recruit CRM case study)](https://recruitcrm.io/blogs/case_studies/mcmahon-careers-succeeds-with-recruit-craft/)
