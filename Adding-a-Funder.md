# For New Funders

Looking to add your new funding group to the Common Funding Application? Great!

1. Talk to UA Budget Committee if you haven't already, they will guide you through the process.
2. Create a CFA account through the [signup page](https://penncfa.com/accounts/register/) with your funding group's desired username and email address.
3. Write up a mission statement for your funding committee.
4. Decide on eligibility questions to apply for funding and what whether there will be additional free-response questions required for people applying for funding from your group.
5. Please send all of the information above to UA Budget Committee and they will ensure the information is complete and correct, then pass it onto Penn Labs to implement the changes.
6. Test your funding account once the changes have been made and report any problems ASAP. You should be all set!

# For Penn Labs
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