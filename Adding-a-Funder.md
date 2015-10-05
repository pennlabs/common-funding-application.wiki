## Creating funding group

1. Ask funding group to create a normal CFA account and request username for account
2. Go to CFA users table on CFA Django Admin and find user
  1. Change the user type to `FUNDER`
  2. Add OSA Contact Email (primary contact email for funding apps)
  3. Add mission statement for funding group
  4. Add cc emails for funding apps to go to (optional)

## Adding Funding Contraints

This is for funding groups that require something in order to be eligible to receive funding.

1. Go to Eligibility Questions table on CFA Django Admin
  1. Add eligibility questions for group
2. Go to Funder Constraints table on CFA Django Admin
  1. Add funder constraint with name of group and eligibility question.
  2. Select No for answer to indicate that saying yes to the eligibility question makes you eligible for funding and vice versa.