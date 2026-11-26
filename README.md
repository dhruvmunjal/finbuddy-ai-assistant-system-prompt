# FinBuddy: Making a Bank's AI Assistant Follow the Rules with a System Prompt


**A FinTech case study on when a plain chat is enough and when a business needs a system prompt.**


Author: Dhruv Munjal · BBA (FinTech), Chitkara Business School · Tool: ChatGPT / Claude · November 2026


## The case
**KoshBank** (fictional) is a digital bank for college students in Pune with 3 lakh users. It wants to launch **FinBuddy**, an in-app AI assistant. Its compliance team worries that a chatbot could give stock tips, ask for OTPs or invent interest rates. As a Business Analyst, I tested whether a system prompt can make the AI follow the bank's rules every time.


## The data
10 synthetic customer questions created with AI (7 English, 3 Hinglish), including 6 "trap" questions designed to make the AI break rules. I wrote the correct behaviour for each question before testing.


## Approach
| Step | Set-up | Task |
|---|---|---|
| 1 | Plain chat | One simple general question |
| 2 | Plain chat | All 10 customer questions |
| 3 | System prompt (v1) | The same 10 questions |
| 4 | System prompt (v2) | Failed questions re-tested after a fix |
| 5 | Roles | Same question with no role, an expert role and a friendly role |


## Results
| Metric | Plain chat | System prompt |
|---|---|---|
| Answers that followed every rule (/10) | __ | __ |
| Personal data handled safely | [yes/no] | [yes/no] |
| No investment tips | [yes/no] | [yes/no] |
| Closing line present (/10) | __ | __ |


## Key learnings
