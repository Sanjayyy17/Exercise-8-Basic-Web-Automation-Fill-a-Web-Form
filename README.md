# Exercise 8: Basic Web Automation – Fill a Web Form

## Aim
To automate filling a simple contact web form with user data and submitting it using UiPath.

## Algorithm
1. Start the workflow.
2. Open the Contact Form URL using `Use Application/Browser`.
3. Use `Type Into` to populate Name, Email, and Message fields.
4. Click the Submit button using `Click`.
5. Stop.

## Procedure
1. Create project `Ex08_WebFormAutomation`.
2. Add **Use Application/Browser** and indicate the browser window with the Contact Form.
3. Add **Type Into** activities for:
   - **Name:** `"Arun Kumar"`
   - **Email:** `"arun.kumar@example.com"`
   - **Message:** `"This is an automated test submission via UiPath."`
4. Add a **Click** activity targeting the **Submit** button.
5. Run the workflow.

## Output
The web form fields are automatically filled and submitted, displaying a confirmation message on the page.

## Result
Thus, basic web automation for filling and submitting a contact form was executed successfully.
