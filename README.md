# fraud-claims-discovery
Product discovery: fraud and account-access claims in retail banking.

## Problem statement
Retail banking customers who report fraud or lose access to their account wait too long for a resolution and feel disbelieved, which erodes trust and drives repeat contacts and complaints.

## Who
Retail banking customers who notice a transaction they did not make, or who are locked out of or lose control of their account.

## Hypotheses to test
1. **Slow resolution hurts more than the loss itself.** Most complaints are about how long it takes to get money back or regain access, not the fraud itself. *I'll test this by checking how many complaints mention delays or timelines.*
2. **Customers feel disbelieved.** Customers who are told "you authorised it" are the most frustrated and the most likely to escalate. *I'll test this by checking how often that is mentioned and whether those complaints were disputed.*
3. **Customers repeat their story across channels.** People have to explain the same issue again by phone, in the app and at a branch. *I'll test this by counting complaints that mention more than one contact or channel.*

## Data
- **Source:** CFPB Consumer Complaint Database
- **Filters:** date received last 12 months (Dec 2025 to Dec 2026); Checking or savings account, Credit card, Money transfer / virtual currency; has narrative
- **Search:** unauthorized OR fraud OR hacked OR "account takeover"
- **Result:** 15,542 complaints, saved as `data/complaints.csv`
- **Link to search:** [paste the link you copied]
