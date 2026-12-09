Fill in each line after the colon and delete lines that do not apply. The AI treats an empty line as unknown and hands the chat to your team.

Team group that gets the report:
Time of the daily report (Asia/Kuala_Lumpur):
Who decides receipts waiting for review:
Who to contact about a wrong figure:
Default language for replies:

SETUP (for the owner; you can delete this part once it works)
1. Deploy your own Cashflow OS and set REPORT_MCP_KEY (a random password) in its settings.
2. In EzyChat Connectors, add Cashflow OS: enter only your deployment's host name (for example mycashflow.vercel.app) and the REPORT_MCP_KEY value. Never give EzyChat the owner key.
3. Turn on "Morning cash report" for this agent only. Never turn it on for an agent that answers customers.
4. Set this agent to answer your internal team group, and add a daily scheduled task to that group: "Post today's cash report from Cashflow OS."
