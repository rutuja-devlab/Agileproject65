US-1:Member Registration
  Given:User is on the registration page.
  When:User enters valid details.
  Then:System creates a new member account.
  
US-2:Member Login
   Given:Member has a registered account.
   When:Member enters correct login details.
   Then:System logs in successfully.
   
US-3:View Membership Plans
   Given:Member is logged in.
   When:Member opens the plans page.
   Then:System displays available membership plans.
   
US-4:Renew Membership
     Given:Member has an existing membership.
     When:Member clicks the renew button.
     Then:System renews memberships.
     
US-5:Add New Members
      Given: Admin is logged in.
      When:Admin enters valid member details.
      Then:System adds the new member.
   
US-6:Manage Payments
     Given: Member has selected a membership plans.
     When:Member makes a payment.
     Then:System records the payment successfully.
   
