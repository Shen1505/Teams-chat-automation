**Teams Group Chat Summarization POC – Documentation**

Objective

**Build a Proof of Concept (POC) to:**

- Monitor operational discussions from Microsoft Teams
- Segregate messages person-wise
- Categorize updates based on shifts:
_Morning Shift: 7 AM – 7 PM
Night Shift: 7 PM – 7 AM_
- Generate summarized operational reports
- Automate daily/weekly summaries using Power Automate and AI
- Business Requirement

**The manager requested a solution that can:**

- Capture messages from an existing Microsoft Teams Group Chat
- Segregate updates based on each individual person
- Categorize messages based on shift timings
- Generate important summaries automatically
- Send weekly summaries/reports automatically
- Use Power Automate and/or LLM-based summarization
- Initial Technical Investigation
- Attempted Approach

**The first implementation approach was:**

Microsoft Teams Group Chat
        ↓
Microsoft Graph API
        ↓
Power Automate
        ↓
AI Summarization

**Technical Challenges Identified**
1. Microsoft Graph API Access Restriction

**Attempted API:**

- GET https://graph.microsoft.com/v1.0/me/chats

**Result:**

- Access blocked
- “Forbidden” error returned

**Reason:**

- Required permissions:
- Chat.Read
- ChatMessage.Read
- Organization requires administrator approval for these permissions
  
2. Teams Connector Limitation in Power Automate

- Investigation performed in Power Automate.

**Available Microsoft Teams actions:**

- Channel-related actions
- Team-related actions
- Meeting-related actions

**Missing actions:**

- Read Group Chat Messages
- List Private Chats
- Retrieve Group Chat History

**Conclusion:**

- Existing tenant restrictions do not expose Teams Group Chat read APIs through Power Automate connectors.

3. Power Automate Desktop Limitation

**Alternative approach attempted:**

- Browser automation
- Teams web automation

**Issue encountered:**

- DLP (Data Loss Prevention) policy violation

**Conclusion:**

- Organization security policies prevent browser automation for Teams extraction.
- Current Conclusion

T**he current organization environment restricts:**

- Microsoft Graph chat access
- Teams Group Chat APIs
- Browser automation

Therefore, direct automated monitoring of an existing Teams Group Chat is currently blocked by enterprise security policies.

Recommended POC Strategy
Recommended Approach

**Proceed with a functional POC using:**

- Teams Channel
OR
- Sample operational data

while maintaining the complete automation architecture.

**Proposed POC Architecture**

Teams Channel / Sample Data
            ↓
Power Automate Trigger
            ↓
Message Storage
            ↓
Shift Segregation
            ↓
Person-wise Grouping
            ↓
AI Summarization
            ↓
Daily / Weekly Reports

**POC Features**
1. Shift Segregation

**Messages categorized into:**

**Shift	Timing**
_Morning Shift	7 AM – 7 PM
Night Shift	7 PM – 7 AM_

2. Person-wise Segregation

Messages grouped based on sender.

Example:

John:
- Selector issue fixed

David:
- Waiting for Dev approval

Sarah:
- Ads escalation pending
3. AI-Based Summarization

**The solution can generate:**

- Important updates
- Blockers
- Pending tasks
- Escalations
- Action items
- Shift handover summaries
  
4. Weekly Reporting

**Automated weekly reports can include:**

- Resolved issues
- Pending escalations
- Frequent blockers
- Operational trends
- Team activity summaries
- Recommended Technology Stack
- Component	Technology
- Workflow Automation	Power Automate
- Collaboration Platform	Microsoft Teams
- Data Storage	SharePoint / Excel
- AI Summarization	Open-source LLM / Azure OpenAI
- Reporting	Power BI (optional)
- Future Production Enhancement

**Once organization approvals are available, the system can be upgraded to production architecture using:**

**Production Architecture**

Teams Group Chat
        ↓
Microsoft Graph API
        ↓
Power Automate
        ↓
AI Processing
        ↓
Operational Dashboards & Reports
Required Production Permissions

**The following Microsoft Graph permissions may be required:**

- Permission
- Chat.Read
- ChatMessage.Read
- Chat.Read.All
- ChatMessage.Read.All

These permissions require administrator approval.

**Key Takeaways**

**Successfully Completed:**

- Requirement analysis
- Architecture design
- Feasibility assessment
- Power Automate investigation
- Teams connector capability analysis
- Security restriction identification
- Alternative solution evaluation
- Current Blockers
- Enterprise Graph API restrictions
- Teams Group Chat API limitations
- DLP policy restrictions
- Final Recommendation

**Proceed with:**

- Functional workflow POC
- Shift segregation
- Person-wise summaries
- Automated reporting
- AI summarization

**using:**

Teams Channel
OR
controlled sample operational data

This POC got block as the teams group chat monitoring needs Admin Access.
