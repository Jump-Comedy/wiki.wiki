## What are we developing?

The ability for customers to pay at the door of a comedy club by using (Stripe Terminal)[https://stripe.com/en-ca/terminal]. Most purchases are made online, but some are made at the door. The organizer of the show will be entering info on their phone or tablet, and then will pass the customer a Stripe terminal who will use their card or phone to pay by tapping, etc. 

## Requirements

Since organizers often hire people to run the door, we can't have the person running the door be required to have a Jump account. This should work in the same way as ticket scanning works with Access Links: organizer creates a link which anyone can use to scan the tickets.


### Managing Payment Links
- The ability for an organizer to create a "payment link" which they can give to someone who can scan tickets at the door.
- Organizer can specify whether the link should work for all events under their account, or events from a particular brand. We could later this to include events belonging to a specific venue or category only.
- Ability to copy this link easily
- Ability to view all links that have been created so far
- Delete a payment link
- Set expiry time on payment link so they don't work after a certain time


### Door Experience

[Here is a visual of the below](https://claude.ai/public/artifacts/83073230-f36b-42c1-846c-7759eda81b67)

Door person clicks on the link and sees the following:
- List of events that they can choose to sell (based on how the link is configured)
- If there are multiple shows in the event, picks the shows (note the plural) that you can sell at the door
- On the next page, have a simple listing where each row is: show info, price, and default quantity set to 1
- Have a change price button next to each show where the price can be set which would apply to all tickets sold for this show at the door
- Admin enters this info and clicks "Next"
- On the next screen the order is summarized and default information is set for First Name, Last Name and Email - they are Door, Door and info@jumpcomedy.com.  The admin an change these if they want
- They press Next and the screen changes to "Waiting for Customer..."
- Terminal is handed to customer who enter their info
- When they process payment, screen changes to "payment successful" and returns back to the page where the show information is shown, and ready for the next order
- If payment fails, customer gets to try again

### Implementation Details

- Use [Stripity](https://hexdocs.pm/stripity_stripe/Stripe.html) for Stripe integration 
- Create POS Location table and where each location relates to a Jump account (ignore current pos_location table and create a different one)
- Create tables to store payment links which map to events for a particular account, brand, etc. Design TBD.
- The actual creation of the order will be done on the NodeJS side where Elixir will call an API to process the order. Two APIs will be needed for this. The first to setup the order, the next to complete it. The completion happens after payment is successful.
- Rest will be done in Elixir. Most functions to return events are already available (e.g., `Amplify.Services.Events`)



